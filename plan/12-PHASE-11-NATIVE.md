# Phase 11: Native Clients (Post-MVP)

**Dependencies:** Phase 7 (OpenAPI client generation)
**Goal:** Build native macOS and iOS clients using SwiftUI with shared code.

---

## 11.1 Swift Package Setup

| Task | File | Description |
|------|------|-------------|
| [ ] **11.1.1** | Generate Swift client | From OpenAPI spec |
| [ ] **11.1.2** | `clients/shared-swift/` | Shared Swift package |

### clients/shared-swift/Package.swift

```swift
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "GettingPomodorosDoneShared",
    platforms: [
        .macOS(.v13),
        .iOS(.v16)
    ],
    products: [
        .library(
            name: "GettingPomodorosDoneAPI",
            targets: ["GettingPomodorosDoneAPI"]
        ),
        .library(
            name: "GettingPomodorosDoneCore",
            targets: ["GettingPomodorosDoneCore"]
        ),
    ],
    dependencies: [
        // Socket.io client for realtime
        .package(url: "https://github.com/socketio/socket.io-client-swift", from: "16.0.0"),
        // Keychain access for secure token storage
        .package(url: "https://github.com/kishikawakatsumi/KeychainAccess", from: "4.2.0"),
    ],
    targets: [
        .target(
            name: "GettingPomodorosDoneAPI",
            path: "Sources/API"
        ),
        .target(
            name: "GettingPomodorosDoneCore",
            dependencies: [
                "GettingPomodorosDoneAPI",
                .product(name: "SocketIO", package: "socket.io-client-swift"),
                .product(name: "KeychainAccess", package: "KeychainAccess"),
            ],
            path: "Sources/Core"
        ),
    ]
)
```

### clients/shared-swift/Sources/Core/AuthManager.swift

```swift
import Foundation
import KeychainAccess
import Combine

@MainActor
public class AuthManager: ObservableObject {
    private let api: GettingPomodorosDoneAPI
    private let keychain = Keychain(service: "com.gettingpomodorosdone.auth")

    @Published public var currentUser: User?
    @Published public var isLoading = true
    @Published public var isAuthenticated: Bool { currentUser != nil }

    private var accessToken: String? {
        get { try? keychain.get("accessToken") }
        set {
            if let value = newValue {
                try? keychain.set(value, key: "accessToken")
            } else {
                try? keychain.remove("accessToken")
            }
        }
    }

    public init(api: GettingPomodorosDoneAPI) {
        self.api = api
        Task {
            await loadSession()
        }
    }

    private func loadSession() async {
        guard let token = accessToken else {
            isLoading = false
            return
        }

        do {
            api.setAuthToken(token)
            currentUser = try await api.getCurrentUser()
        } catch {
            // Token expired or invalid
            accessToken = nil
            print("Session expired: \(error)")
        }
        isLoading = false
    }

    public func signIn(email: String, password: String) async throws {
        let response = try await api.signIn(email: email, password: password)
        accessToken = response.accessToken
        api.setAuthToken(response.accessToken)
        currentUser = response.user
    }

    public func signUp(email: String, password: String) async throws {
        let response = try await api.signUp(email: email, password: password)
        accessToken = response.accessToken
        api.setAuthToken(response.accessToken)
        currentUser = response.user
    }

    public func signOut() async throws {
        try await api.signOut()
        accessToken = nil
        api.clearAuthToken()
        currentUser = nil
    }
}
```

### clients/shared-swift/Sources/Core/RealtimeManager.swift

```swift
import Foundation
import SocketIO
import Combine

@MainActor
public class RealtimeManager: ObservableObject {
    private var manager: SocketManager?
    private var socket: SocketIOClient?

    @Published public var isConnected = false
    @Published public var timerState: TimerState?

    public let taskUpdated = PassthroughSubject<Task, Never>()
    public let taskDeleted = PassthroughSubject<String, Never>()
    public let pomodoroCompleted = PassthroughSubject<Pomodoro, Never>()

    public init() {}

    public func connect(serverURL: URL, token: String) {
        manager = SocketManager(
            socketURL: serverURL,
            config: [
                .log(false),
                .compress,
                .extraHeaders(["Authorization": "Bearer \(token)"])
            ]
        )

        socket = manager?.defaultSocket

        setupEventHandlers()
        socket?.connect()
    }

    public func disconnect() {
        socket?.disconnect()
        socket = nil
        manager = nil
        isConnected = false
    }

    private func setupEventHandlers() {
        socket?.on(clientEvent: .connect) { [weak self] _, _ in
            Task { @MainActor in
                self?.isConnected = true
            }
        }

        socket?.on(clientEvent: .disconnect) { [weak self] _, _ in
            Task { @MainActor in
                self?.isConnected = false
            }
        }

        // Timer state updates
        socket?.on("timer:state") { [weak self] data, _ in
            guard let dict = data.first as? [String: Any],
                  let state = try? TimerState(from: dict) else { return }
            Task { @MainActor in
                self?.timerState = state
            }
        }

        // Task updates
        socket?.on("task:updated") { [weak self] data, _ in
            guard let dict = data.first as? [String: Any],
                  let task = try? Task(from: dict) else { return }
            self?.taskUpdated.send(task)
        }

        socket?.on("task:deleted") { [weak self] data, _ in
            guard let taskId = data.first as? String else { return }
            self?.taskDeleted.send(taskId)
        }

        // Pomodoro completion
        socket?.on("timer:complete") { [weak self] data, _ in
            guard let dict = data.first as? [String: Any],
                  let pomodoro = try? Pomodoro(from: dict) else { return }
            self?.pomodoroCompleted.send(pomodoro)
        }
    }

    // Timer control methods
    public func startTimer(taskId: String) {
        socket?.emit("timer:start", ["taskId": taskId])
    }

    public func pauseTimer() {
        socket?.emit("timer:pause")
    }

    public func resumeTimer() {
        socket?.emit("timer:resume")
    }

    public func stopTimer() {
        socket?.emit("timer:stop")
    }
}
```

### clients/shared-swift/Sources/Core/TaskRepository.swift

```swift
import Foundation
import Combine

@MainActor
public class TaskRepository: ObservableObject {
    private let api: GettingPomodorosDoneAPI
    private let db: LocalDatabase

    @Published public var tasks: [Task] = []
    @Published public var isLoading = false
    @Published public var error: Error?

    public init(api: GettingPomodorosDoneAPI, db: LocalDatabase) {
        self.api = api
        self.db = db
    }

    public func fetchTasks(status: TaskStatus? = nil) async {
        isLoading = true
        error = nil

        do {
            // First, emit cached data
            tasks = try await db.getTasks(status: status)

            // Then fetch from network
            let response = try await api.listTasks(status: status?.rawValue)

            // Update cache
            try await db.upsertTasks(response.data)

            // Emit updated data
            tasks = response.data
        } catch {
            self.error = error
        }

        isLoading = false
    }

    public func createTask(_ task: TaskCreate) async throws -> Task {
        // Optimistic update
        let tempTask = Task(
            id: UUID().uuidString,
            title: task.title,
            status: .inbox
            // ... other fields with defaults
        )
        tasks.insert(tempTask, at: 0)

        do {
            let created = try await api.createTask(task)

            // Replace temp with real
            if let index = tasks.firstIndex(where: { $0.id == tempTask.id }) {
                tasks[index] = created
            }

            // Update cache
            try await db.upsertTask(created)

            return created
        } catch {
            // Rollback optimistic update
            tasks.removeAll { $0.id == tempTask.id }
            throw error
        }
    }

    public func updateTask(id: String, update: TaskUpdate) async throws -> Task {
        let updated = try await api.updateTask(id: id, update: update)

        if let index = tasks.firstIndex(where: { $0.id == id }) {
            tasks[index] = updated
        }

        try await db.upsertTask(updated)

        return updated
    }

    public func deleteTask(id: String) async throws {
        try await api.deleteTask(id: id)
        tasks.removeAll { $0.id == id }
        try await db.deleteTask(id: id)
    }
}
```

---

## 11.2 macOS App

| Task | File | Description |
|------|------|-------------|
| [ ] **11.2.1** | Xcode project | Create project |
| [ ] **11.2.2** | Auth flow | Login/register |
| [ ] **11.2.3** | Task list | Inbox view |
| [ ] **11.2.4** | Kanban board | Board view |
| [ ] **11.2.5** | Pomodoro timer | Timer view |
| [ ] **11.2.6** | Menu bar widget | Timer in menu |
| [ ] **11.2.7** | Offline sync | Local persistence |

### clients/macos/GettingPomodorosDone/App/GettingPomodorosDoneApp.swift

```swift
import SwiftUI
import GettingPomodorosDoneCore

@main
struct GettingPomodorosDoneApp: App {
    @StateObject private var authManager: AuthManager
    @StateObject private var realtimeManager = RealtimeManager()
    @StateObject private var appState = AppState()

    init() {
        let api = GettingPomodorosDoneAPI(baseURL: Config.apiURL)
        _authManager = StateObject(wrappedValue: AuthManager(api: api))
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environmentObject(authManager)
                .environmentObject(realtimeManager)
                .environmentObject(appState)
                .onAppear {
                    // Connect to realtime when authenticated
                    if authManager.isAuthenticated,
                       let token = authManager.accessToken {
                        realtimeManager.connect(
                            serverURL: Config.socketURL,
                            token: token
                        )
                    }
                }
        }
        .commands {
            CommandGroup(after: .newItem) {
                Button("New Task") {
                    appState.showNewTaskSheet = true
                }
                .keyboardShortcut("n", modifiers: .command)
            }
        }

        // Menu bar extra for timer
        MenuBarExtra {
            MenuBarTimerView()
                .environmentObject(appState)
                .environmentObject(realtimeManager)
        } label: {
            if let state = realtimeManager.timerState, state.isActive {
                Text(formatTime(state.remaining))
            } else {
                Image(systemName: "timer")
            }
        }
        .menuBarExtraStyle(.window)
    }
}
```

### clients/macos/GettingPomodorosDone/Features/Tasks/InboxView.swift

```swift
import SwiftUI
import GettingPomodorosDoneCore

struct InboxView: View {
    @StateObject private var viewModel = InboxViewModel()
    @State private var newTaskTitle = ""

    var body: some View {
        VStack(spacing: 0) {
            // Quick add
            HStack {
                TextField("Add a task...", text: $newTaskTitle)
                    .textFieldStyle(.roundedBorder)
                    .onSubmit(createTask)

                Button(action: createTask) {
                    Label("Add", systemImage: "plus")
                }
                .disabled(newTaskTitle.isEmpty)
            }
            .padding()

            Divider()

            // Task list
            if viewModel.isLoading {
                ProgressView()
                    .frame(maxHeight: .infinity)
            } else if viewModel.tasks.isEmpty {
                ContentUnavailableView(
                    "No Tasks",
                    systemImage: "tray",
                    description: Text("Add a task to get started")
                )
            } else {
                List(viewModel.tasks) { task in
                    TaskRow(task: task)
                        .onTapGesture {
                            viewModel.selectedTask = task
                        }
                }
            }
        }
        .navigationTitle("Inbox")
        .task {
            await viewModel.loadTasks()
        }
        .sheet(item: $viewModel.selectedTask) { task in
            TaskDetailView(task: task)
        }
    }

    private func createTask() {
        guard !newTaskTitle.isEmpty else { return }

        Task {
            try await viewModel.createTask(title: newTaskTitle)
            newTaskTitle = ""
        }
    }
}

struct TaskRow: View {
    let task: Task

    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text(task.title)
                    .font(.headline)

                if let description = task.description {
                    Text(description)
                        .font(.caption)
                        .foregroundStyle(.secondary)
                        .lineLimit(1)
                }
            }

            Spacer()

            PriorityBadge(priority: task.priority)

            if let estimate = task.estimatedPomodoros {
                Text("\(task.completedPomodoros)/\(estimate) 🍅")
                    .font(.caption)
                    .foregroundStyle(.secondary)
            }
        }
        .padding(.vertical, 4)
    }
}
```

### clients/macos/GettingPomodorosDone/Features/Pomodoro/PomodoroTimerView.swift

```swift
import SwiftUI
import GettingPomodorosDoneCore

struct PomodoroTimerView: View {
    @EnvironmentObject var realtimeManager: RealtimeManager
    @StateObject private var viewModel = PomodoroViewModel()

    var body: some View {
        VStack(spacing: 24) {
            // Timer display
            Text(formatTime(realtimeManager.timerState?.remaining ?? 1500))
                .font(.system(size: 72, weight: .light, design: .monospaced))
                .monospacedDigit()

            // Task info
            if let taskTitle = realtimeManager.timerState?.taskTitle {
                Text(taskTitle)
                    .font(.headline)
                    .foregroundStyle(.secondary)
            }

            // Controls
            HStack(spacing: 16) {
                if let state = realtimeManager.timerState, state.isActive {
                    Button(action: {
                        if state.isPaused {
                            realtimeManager.resumeTimer()
                        } else {
                            realtimeManager.pauseTimer()
                        }
                    }) {
                        Label(
                            state.isPaused ? "Resume" : "Pause",
                            systemImage: state.isPaused ? "play.fill" : "pause.fill"
                        )
                    }
                    .buttonStyle(.bordered)

                    Button(action: { realtimeManager.stopTimer() }) {
                        Label("Stop", systemImage: "stop.fill")
                    }
                    .buttonStyle(.bordered)
                    .tint(.red)
                } else {
                    Button(action: { viewModel.showTaskPicker = true }) {
                        Label("Start Pomodoro", systemImage: "play.fill")
                    }
                    .buttonStyle(.borderedProminent)
                    .controlSize(.large)
                }
            }
        }
        .padding(32)
        .onReceive(realtimeManager.pomodoroCompleted) { _ in
            sendNotification()
            playSound()
        }
        .sheet(isPresented: $viewModel.showTaskPicker) {
            TaskPickerView { task in
                realtimeManager.startTimer(taskId: task.id)
            }
        }
    }

    private func formatTime(_ seconds: Int) -> String {
        let mins = seconds / 60
        let secs = seconds % 60
        return String(format: "%02d:%02d", mins, secs)
    }

    private func sendNotification() {
        let content = UNMutableNotificationContent()
        content.title = "Pomodoro Complete!"
        content.body = "Time for a break."
        content.sound = .default

        let request = UNNotificationRequest(
            identifier: UUID().uuidString,
            content: content,
            trigger: nil
        )

        UNUserNotificationCenter.current().add(request)
    }

    private func playSound() {
        NSSound(named: "Glass")?.play()
    }
}
```

---

## 11.3 iOS App

| Task | File | Description |
|------|------|-------------|
| [ ] **11.3.1** | Xcode project | Create iOS project |
| [ ] **11.3.2** | iOS UI adaptations | Mobile layouts |
| [ ] **11.3.3** | Push notifications | Remote notifications |

### clients/ios/GettingPomodorosDone/Features/Tasks/TaskListView.swift

```swift
import SwiftUI
import GettingPomodorosDoneCore

struct TaskListView: View {
    @StateObject private var viewModel = TaskListViewModel()
    @State private var showingNewTask = false

    var body: some View {
        NavigationStack {
            List {
                ForEach(viewModel.tasks) { task in
                    NavigationLink(value: task) {
                        TaskRowView(task: task)
                    }
                    .swipeActions(edge: .trailing) {
                        Button(role: .destructive) {
                            Task { try await viewModel.deleteTask(task.id) }
                        } label: {
                            Label("Delete", systemImage: "trash")
                        }
                    }
                    .swipeActions(edge: .leading) {
                        Button {
                            Task {
                                try await viewModel.updateTask(
                                    id: task.id,
                                    update: TaskUpdate(status: .completed)
                                )
                            }
                        } label: {
                            Label("Complete", systemImage: "checkmark")
                        }
                        .tint(.green)
                    }
                }
            }
            .navigationTitle("Inbox")
            .navigationDestination(for: Task.self) { task in
                TaskDetailView(taskId: task.id)
            }
            .toolbar {
                ToolbarItem(placement: .primaryAction) {
                    Button {
                        showingNewTask = true
                    } label: {
                        Image(systemName: "plus")
                    }
                }
            }
            .refreshable {
                await viewModel.refresh()
            }
        }
        .sheet(isPresented: $showingNewTask) {
            NewTaskSheet(onCreate: viewModel.createTask)
        }
    }
}
```

---

## 11.4 App Distribution

| Task | Description |
|------|-------------|
| [ ] **11.4.1** | TestFlight setup | Beta testing |
| [ ] **11.4.2** | App Store Connect | macOS/iOS submission |
| [ ] **11.4.3** | Notarization | macOS direct distribution |

### Distribution Checklist

**macOS**
- [ ] App icon (all sizes)
- [ ] App sandbox entitlements
- [ ] Hardened runtime
- [ ] Notarization with Apple
- [ ] DMG installer
- [ ] Mac App Store submission (optional)

**iOS**
- [ ] App icon (all sizes)
- [ ] Launch screen
- [ ] Privacy descriptions (camera, notifications)
- [ ] Push notification capability
- [ ] TestFlight build
- [ ] App Store submission

---

## Verification Checklist

- [ ] Swift package builds
- [ ] macOS app launches
- [ ] iOS app launches
- [ ] Auth flow works on both platforms (JWT-based)
- [ ] Tasks sync between web and native
- [ ] Timer syncs in real-time via Socket.io
- [ ] Offline mode works
- [ ] Menu bar widget shows timer
- [ ] Push notifications work (iOS)
- [ ] TestFlight builds deploy
