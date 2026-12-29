# Native iOS, Objective-C & Flutter — Tài liệu ôn tập trực quan (Cơ bản → Nâng cao)

> **Mục tiêu:** Ôn từ **gốc rễ** lên **thực chiến** cho vị trí **Mid–Senior iOS Developer** (Swift, SwiftUI, UIKit, Core Data/Realm/SwiftData, RESTful API, Git, End-to-End Ownership, AI & CLI Fluency), kèm đầy đủ **Objective-C**, **Flutter** và **Bảo mật ứng dụng**.
>
> **Cách đọc:** Mỗi mục đều đi theo nhịp dễ nhớ: **1) Hình dung đời thường** (để não bắt được bản chất) → **2) Đặt tên kỹ thuật & Code `PocketTask`** → **3) Bẫy phỏng vấn (PV hay siết)**.

---

## Mục lục

1. [Một app để nhớ hết: Kiến trúc `PocketTask`](#1-một-app-để-nhớ-hết-kiến-trúc-pockettask)
2. [Swift Core, Memory & Performance](#2-swift-core-memory--performance)
3. [Modern Concurrency & GCD (Swift 6 Ready)](#3-modern-concurrency--gcd-swift-6-ready)
4. [Objective-C & Interop (Hai thế hệ chung một nhà)](#4-objective-c--interop-hai-thế-hệ-chung-một-nhà)
5. [UI Engineering: SwiftUI & UIKit](#5-ui-engineering-swiftui--uikit)
6. [Architecture, Patterns & Dependency Injection](#6-architecture-patterns--dependency-injection)
7. [Data Persistence: Lưu ở đâu cho đúng?](#7-data-persistence-lưu-ở-đâu-cho-đúng)
8. [Networking, Security & Keychain](#8-networking-security--keychain)
9. [Reactive: Combine & RxSwift](#9-reactive-combine--rxswift)
10. [Bảo mật ứng dụng (Chống soi API, lộ key & reverse)](#10-bảo-mật-ứng-dụng-chống-soi-api-lộ-key--reverse)
11. [Flutter & Dart (Cross-Platform)](#11-flutter--dart-cross-platform)
12. [AI-Driven Productivity & CLI Fluency](#12-ai-driven-productivity--cli-fluency)
13. [Testing, Instruments, CI/CD & Production Debug](#13-testing-instruments-cicd--production-debug)
14. [PV thực chiến: HR, Behavior & STAR](#14-pv-thực-chiến-hr-behavior--star)
15. [Checklist phỏng vấn nhanh](#15-checklist-phỏng-vấn-nhanh)
16. [System Design iOS: Sync, Deep Link, Push & StoreKit 2](#16-system-design-ios-sync-deep-link-push--storekit-2)
17. [Câu hỏi thực chiến & đáp án mẫu (`PocketTask`)](#17-câu-hỏi-thực-chiến--đáp-án-mẫu-pockettask)
18. [Live coding & thuật toán](#18-live-coding--thuật-toán)
19. [Phát hành, chất lượng & quyền riêng tư](#19-phát-hành-chất-lượng--quyền-riêng-tư)
20. [Lộ trình ôn 7 ngày](#20-lộ-trình-ôn-7-ngày)

---

## 1. Một app để nhớ hết: Kiến trúc `PocketTask`

**Hình dung:** Thay vì học thuộc lòng 20 định nghĩa rời rạc, hãy tưởng tượng cả cuốn tài liệu này đang xoay quanh **một app duy nhất là `PocketTask`** (app ghi chú công việc dùng được cả khi mất mạng, có tìm kiếm nhanh, đính kèm ảnh và tóm tắt bằng AI).

### Hành trình của một lần mở app

1. **Mở cửa & kiểm tra an toàn:** App gọi module cũ bằng **Objective-C** (`ObjCSecurityHelper`) để ngó xem có ai đang gắn debugger hay jailbreak máy không.
2. **Lấy chìa khóa:** Đọc `accessToken` từ **Keychain** (két sắt hệ thống), tuyệt đối không để token trong `UserDefaults`.
3. **Hiện dữ liệu ngay (Offline-first):** Móc danh sách task từ DB trên máy (**SwiftData / Core Data / Realm**) lên màn hình trước để user không phải nhìn màn hình trắng lúc mất mạng.
4. **Đồng bộ ngầm & đổi vé (Single-flight Refresh):** Gọi API lấy dữ liệu mới. Nếu chẳng may 5 request cùng vấp lỗi `401` hết hạn, **`TokenManager` (`actor`)** đứng ra làm người xếp hàng — chỉ đổi token đúng 1 lần rồi cho các request khác dùng chung.
5. **Tìm kiếm mượt:** User gõ ô search → **Combine / RxSwift** chờ ngừng gõ (`debounce`), bỏ từ trùng (`removeDuplicates`), và hủy request cũ (`switchToLatest` / `flatMapLatest`) để kết quả cũ không đè kết quả mới.
6. **Chơi chung SwiftUI + UIKit:** Bấm vào một task ở màn SwiftUI sẽ mở màn chi tiết viết bằng **UIKit** (`DiffableDataSource`) thông qua **Coordinator** — đúng chất dự án thực tế có cả cũ lẫn mới.
7. **Ảnh nhẹ máy:** Ảnh đính kèm được thu nhỏ (**downsample**) đúng bằng kích thước hiển thị ngay lúc giải nén để cuộn list không bị giật hay tràn RAM.
8. **Bản Flutter đi kèm:** Dùng **BLoC** quản lý state, đẩy việc parse JSON nặng sang **Isolate** (luồng riêng), và gọi hàm bảo mật native qua **MethodChannel**.

### Sơ đồ thư mục

```text
PocketTask/
├── App/
│   ├── PocketTaskApp.swift
│   └── AppContainer.swift
├── Domain/
│   ├── Entities/TaskItem.swift
│   ├── Repositories/TaskRepository.swift
│   └── UseCases/SyncTasksUseCase.swift
├── Data/
│   ├── Network/Endpoint.swift, APIClient.swift, PinningSessionDelegate.swift, DTOs.swift
│   ├── Persistence/KeychainStore.swift, TaskSwiftDataStore.swift, TaskCoreDataStack.swift, TaskRealmStore.swift
│   └── Security/ObjCSecurityHelper.h, ObjCSecurityHelper.m, AppAttestManager.swift
├── Presentation/
│   ├── SwiftUI/TaskListView.swift, TaskSearchViewModel.swift
│   ├── UIKit/TaskDetailViewController.swift, AppCoordinator.swift
│   └── Shared/DesignSystem.swift, ImageDownsampler.swift
├── Packages/
│   └── CoreNetworking/
├── Tests/
│   └── TaskSearchViewModelTests.swift
└── flutter_companion/
    └── lib/bloc/, lib/isolate/, lib/channel/
```

---

## 2. Swift Core, Memory & Performance

### 2.1 `struct` vs `class` & Copy-on-Write (photocopy vs Google Doc)

**Hình dung:** `struct` giống **tờ photocopy** — đưa cho bạn B một bản, bạn B gạch xóa thì tờ của bạn A vẫn nguyên vẹn. `class` giống **một link Google Doc** — ai mở link sửa gì thì mọi người cùng thấy.

Còn **Copy-on-Write (CoW)** giống kiểu tiết kiệm giấy: khi bạn photocopy một cuốn sách dày, người ta chưa in ra liền mà cho hai bạn đọc chung một cuốn. Chỉ tới khi một người cầm bút muốn sửa trang nào, lúc đó mới thực sự photo ra bản riêng.

| Tiêu chí | `struct` | `class` |
| --- | --- | --- |
| Bản chất | Value semantics (bản riêng) | Reference semantics (dùng chung) |
| Nơi ở trong RAM | Thường nằm gọn ngay chỗ chứa nó (stack; hoặc heap nếu nằm trong class/escaping closure) | Heap + ARC đếm số người giữ |
| Kế thừa | Chỉ ký protocol | Kế thừa 1 class cha + protocol |
| `deinit` | Không có | Có |
| So sánh cùng một bản? | Dùng `==` (so nội dung) | Dùng `===` (so địa chỉ) |

```swift
struct TaskItem: Identifiable, Equatable, Sendable {
    let id: UUID
    var title: String
    var isCompleted: Bool
    var updatedAt: Date

    mutating func toggle() {
        isCompleted.toggle()
        updatedAt = .now
    }
}

final class ByteBufferBox {
    var bytes: [UInt8]
    init(bytes: [UInt8]) { self.bytes = bytes }
}

struct AttachmentPayload {
    private var box: ByteBufferBox
    init(bytes: [UInt8]) { self.box = ByteBufferBox(bytes: bytes) }

    mutating func append(_ chunk: [UInt8]) {
        // Chỉ nhân bản mảng byte khi có > 1 người đang cùng cầm box này
        if !isKnownUniquelyReferenced(&box) {
            box = ByteBufferBox(bytes: box.bytes)
        }
        box.bytes.append(contentsOf: chunk)
    }
}
```

**Bẫy PV:**
- `struct` vẫn bị **race** nếu nhiều luồng cùng ghi vào một biến `var` chung.
- `struct` chứa một biến `var` kiểu `class` bên trong thì khi copy `struct`, cái `class` đó **không** được copy sâu — hai bên vẫn sửa chung object `class` đó.
- `[UInt8]` vốn có sẵn CoW rồi, `AttachmentPayload` ở trên chỉ để bạn hiểu cách CoW vận hành bên dưới.

### 2.2 Optional, Closure, Error Handling & POP

- **Optional (“có thể có, có thể không”):** Ưu tiên `guard let` (thoát sớm) và `??` (giá trị mặc định). Tránh dùng `!` bừa bãi kẻo app crash.
- **Closure:** Mặc định là non-escaping (chạy xong trong thân hàm rồi hủy). Gắn `@escaping` khi hàm giữ closure lại để chạy sau (gọi API xong mới báo). *Lưu ý:* bản thân `@escaping` không tự gây leak — leak chỉ xảy ra khi hai bên **ôm chặt nhau**.
- **Error Handling (“báo rõ chuyện gì xảy ra”):** Tách rõ lỗi mạng (`NetworkError`) và lỗi nghiệp vụ (`DomainError`). Đừng nuốt lỗi bằng `try?` ở tầng logic vì sẽ mù tịt khi debug.
- **POP (bản hợp đồng):** Viết `protocol` như một bản hợp đồng *"ai ký thì phải làm được việc này"*, nhờ đó lúc test chỉ cần đưa đồ giả (mock) ký cùng hợp đồng vào.

```swift
protocol TaskRepository: Sendable {
    func fetchTasks(query: String) async throws -> [TaskItem]
    func toggleTask(id: UUID) async throws -> TaskItem
}

enum AppError: LocalizedError, Equatable {
    case unauthorized
    case offline
    case decodingFailed
    case server(statusCode: Int)

    var errorDescription: String? {
        switch self {
        case .unauthorized: "Phiên đăng nhập đã hết hạn."
        case .offline: "Không có kết nối mạng, đang dùng dữ liệu máy."
        case .decodingFailed: "Dữ liệu trả về không đúng định dạng."
        case .server(let code): "Lỗi máy chủ (\(code))."
        }
    }
}
```

### 2.3 ARC, Retain Cycle, `weak` vs `unowned` & Method Dispatch

**Hình dung:** **ARC** giống người đếm xem *"còn bao nhiêu tay đang cầm object này"*. Về 0 là dọn khỏi RAM. **Retain cycle** là cảnh **hai người nắm tóc nhau** — không ai chịu buông nên cả hai nằm lì trong RAM (memory leak).

- **`weak` (“nắm hờ”):** Đối tượng kia chết thì tay tự buông, biến thành `nil` (Optional). Mặc định ưu tiên cho delegate và closure.
- **`unowned` (“tin tưởng tuyệt đối”):** Không phải Optional. Dùng khi chắc chắn 100% đối tượng kia luôn sống lâu hơn mình — lỡ đoán sai mà gọi vào là **crash ngay**.
- **Method Dispatch (biết số máy vs tra danh bạ):**
  1. **Static/Direct:** Đã biết đích danh hàm lúc build (`struct`, `final class`, free function) — nhanh nhất.
  2. **Virtual (vtable):** Tra bảng theo kiểu object thật đang nằm trong biến (class có `override`).
  3. **Message send:** Nhắn qua tổng đài Obj-C (`@objc dynamic`) — hỗ trợ KVO/swizzling nhưng chậm hơn.
- **Protocol dispatch:** Hàm khai báo trong `protocol` đi qua **witness table** (chạy theo kiểu thật). Hàm chỉ viết thêm trong `extension` mà không có tên trong `protocol` sẽ chạy theo kiểu khai báo bên ngoài (static).

```swift
protocol Greeter { func hello() }
extension Greeter {
    func hello() { print("default hello") }
    func bye()   { print("default bye") }      // không khai báo trong protocol
}
struct VN: Greeter {
    func hello() { print("xin chào") }
    func bye()   { print("tạm biệt") }
}
let g: any Greeter = VN()
g.hello()   // "xin chào"    (tra witness table)
g.bye()     // "default bye" (chạy theo kiểu khai báo `Greeter`)
```

```swift
@MainActor
final class SyncCoordinator {
    var onProgress: ((Double) -> Void)?
    private var syncTask: Task<Void, Never>?

    func start(repository: any TaskRepository) {
        syncTask?.cancel()                       // gọi 2 lần không đẻ ra 2 vòng lặp
        syncTask = Task { [weak self] in         // nắm hờ self để object còn deinit được
            while !Task.isCancelled {
                do {
                    try await Task.sleep(for: .seconds(30))
                    _ = try await repository.fetchTasks(query: "")
                    self?.onProgress?(1.0)
                } catch is CancellationError {
                    return
                } catch {
                    // log lỗi, thử lại chu kỳ sau
                }
            }
        }
    }

    deinit { syncTask?.cancel() }
}
```

### 2.4 `some` vs `any` (Hộp kín biết loại vs Hộp thập cẩm)

| | `some P` (opaque) | `any P` (existential) |
| --- | --- | --- |
| Hình dung | Một kiểu cố định, chỉ giấu tên với người gọi | Chiếc hộp chứa đủ thứ kiểu khác nhau lúc chạy |
| Tốc độ | Nhanh (compiler tối ưu được) | Chậm hơn một chút (tốn chi phí gói/mở hộp) |
| Dùng khi | Trả về/nhận 1 kiểu duy nhất | Mảng trộn nhiều kiểu, lưu dependency DI |

```swift
func render(_ items: [some Identifiable]) {}      // cả mảng cùng 1 kiểu
func renderMixed(_ items: [any Identifiable]) {}  // mỗi phần tử một kiểu cũng được

protocol Cache<Key, Value> {
    associatedtype Key: Hashable
    associatedtype Value
    func value(for key: Key) -> Value?
}
```

### 2.5 Mấy câu nền tảng hay bị "hỏi xoáy"

- **`let` với class:** Khóa cái dây trỏ tới object (không đổi sang object khác được), nhưng vẫn sửa được property `var` bên trong object đó.
- **`lazy var`:** Dùng lần đầu mới tạo, **không** thread-safe. `static let` thì vừa lazy vừa thread-safe.
- **`willSet` / `didSet`:** Không chạy khi gán giá trị ngay trong `init` của chính kiểu đó.
- **Access control:** `open` > `public` > `package` > `internal` > `fileprivate` > `private`. Chỉ `open` mới cho module khác kế thừa/override.
- **`Equatable` / `Hashable`:** Hai thứ bằng nhau (`==`) bắt buộc phải có cùng `hashValue`.
- **Big-O hay gặp:** `Array.contains` là O(n), `Set`/`Dictionary` tra cứu trung bình O(1), `insert(at: 0)` là O(n).

---

## 3. Modern Concurrency & GCD (Swift 6 Ready)

### 3.1 GCD (xếp hàng việc)

**Hình dung:** **Serial queue** là một quầy giao dịch — người trước xong mới tới người sau. **Concurrent queue** là mở nhiều quầy song song — ai xong trước đi trước, không hứa trước thứ tự.

- **Deadlock kinh điển:** Gọi `DispatchQueue.main.sync` khi đang đứng ngay trên main thread (tự chờ chính mình xong mới cho mình đi tiếp).
- **Barrier:** Cho nhiều người đọc cùng lúc, nhưng khi có block `barrier` vào ghi thì tất cả đợi ghi xong một mình rồi mới mở lại.
- **Semaphore:** Phát vé giới hạn số việc chạy song song (ưu tiên `actor` / `TaskGroup` trong code mới).

### 3.2 `async/await`, `Task`, `actor` & `MainActor`

**Hình dung:** `actor` giống **căn phòng có khóa**, mỗi thời điểm chỉ 1 caller được bước vào sờ vào dữ liệu bên trong. Nhờ vậy không cần tự rải `NSLock` khắp nơi.

**Chuyện `TokenManager` (Single-flight Refresh):** Khi 5 request cùng vấp `401` chạy vào quầy xin đổi token mới, `TokenManager` chỉ để người đầu tiên đi gọi API refresh; 4 người sau đứng chờ kết quả chung của `refreshTask` rồi xài lại token mới.

```swift
actor TokenManager {
    private var token: String?
    private var refreshTask: Task<String, Error>?
    private var generation = 0                        // tăng mỗi khi logout
    private let refresh: @Sendable () async throws -> String

    init(token: String?, refresh: @escaping @Sendable () async throws -> String) {
        self.token = token
        self.refresh = refresh
    }

    func validToken() async throws -> String {
        if let refreshTask { return try await refreshTask.value }
        if let token { return token }
        return try await startRefresh()
    }

    /// Gọi khi nhận 401. `rejected` là token đã bị server từ chối.
    func refreshedToken(replacing rejected: String) async throws -> String {
        if let refreshTask { return try await refreshTask.value }
        if let token, token != rejected { return token }   // có người đã refresh xong rồi
        return try await startRefresh()
    }

    func invalidate() {
        generation += 1
        token = nil
        refreshTask?.cancel()
        refreshTask = nil
    }

    private func startRefresh() async throws -> String {
        let current = generation
        let task = Task<String, Error> {
            defer { if current == generation { refreshTask = nil } }
            let newToken = try await refresh()
            guard current == generation else { throw CancellationError() }  // lỡ logout giữa chừng
            token = newToken
            return newToken
        }
        refreshTask = task
        return try await task.value
    }
}
```

**Bẫy PV (Reentrancy):** `actor` chặn được *data race* (2 người ghi đè RAM cùng lúc), nhưng **không** chặn *logic race* — vì lúc chạm chữ `await`, phòng mở khóa cho người khác vào. Sau `await`, luôn kiểm tra lại trạng thái (`generation`, `token != rejected`).

### 3.3 Cancellation, Continuation & điểm mới Swift 6.x

- **Hủy task là tự giác:** `cancel()` chỉ dựng cờ báo hiệu. Code bên trong phải gặp `await` hỗ trợ cancel hoặc tự kiểm tra `try Task.checkCancellation()`.
- **`Task {}` vs `Task.detached`:** `Task {}` thừa hưởng actor và độ ưu tiên nơi gọi; `detached` thì cắt đứt hoàn toàn. Cả hai đều là unstructured (cha bị hủy không tự kéo con theo).
- **Continuation:** Bọc callback cũ sang `async/await`. Luật thép: gọi `resume` **đúng 1 lần** (0 lần: treo vĩnh viễn; 2 lần: crash app).

```swift
func legacyLoad() async throws -> Data {
    try await withCheckedThrowingContinuation { continuation in
        LegacySDK.load { result in continuation.resume(with: result) }
    }
}
```

- **Đừng làm nghẹt luồng:** Tránh gọi `semaphore.wait()` hay `sleep()` bên trong code `async`.
- **Swift 6.2 / 6.4:** Swift 6.2 có tùy chọn mặc định `@MainActor` cho module UI và dùng `@concurrent` khi muốn chạy nền thật; Swift 6.4 cho phép `await` trong `defer`.

---

## 4. Objective-C & Interop (Hai thế hệ chung một nhà)

**Hình dung:** Swift giống ngôn ngữ thế hệ mới gọn gàng, còn Objective-C là "tầng móng di sản" vẫn hay gặp trong SDK thanh toán, thư viện cũ hoặc module bảo mật. Học để đọc hiểu, nối cầu mượt và không bỡ ngỡ khi debug.

### 4.1 Runtime, Category & nối cầu sang Swift

- **Runtime:** Gọi hàm trong Obj-C bản chất là gửi tin nhắn `objc_msgSend(target, @selector(foo:), arg)`. `SEL` là tên tin nhắn, `IMP` là địa chỉ đoạn code sẽ chạy.
- **Category vs Class Extension:** Category gắn thêm hàm cho class có sẵn (không thêm biến lưu trữ trực tiếp được). Class Extension (`@interface Foo ()`) dùng để giấu biến/hàm private.
- **Bridging:** Dùng Bridging Header (hoặc modulemap trong SPM), `@objc`, `@objcMembers`. Đặc biệt hàm Obj-C nhận `NSError **` sẽ tự biến thành hàm `throws` rất gọn khi gọi từ Swift.

```objc
// ObjCSecurityHelper.h
#import <Foundation/Foundation.h>

NS_ASSUME_NONNULL_BEGIN
@interface ObjCSecurityHelper : NSObject
+ (BOOL)isDebuggerAttached;
+ (nullable NSString *)normalizeTaskTitle:(NSString *)raw error:(NSError *_Nullable *_Nullable)error;
@end
NS_ASSUME_NONNULL_END
```

```objc
// ObjCSecurityHelper.m
#import "ObjCSecurityHelper.h"
#import <sys/sysctl.h>
#import <unistd.h>

@implementation ObjCSecurityHelper

+ (BOOL)isDebuggerAttached {
    int mib[4] = { CTL_KERN, KERN_PROC, KERN_PROC_PID, getpid() };
    struct kinfo_proc info;
    size_t size = sizeof(info);
    memset(&info, 0, sizeof(info));
    if (sysctl(mib, 4, &info, &size, NULL, 0) != 0) {
        return NO;
    }
    return (info.kp_proc.p_flag & P_TRACED) != 0;
}

+ (nullable NSString *)normalizeTaskTitle:(NSString *)raw error:(NSError *_Nullable *_Nullable)error {
    NSString *trimmed = [raw stringByTrimmingCharactersInSet:[NSCharacterSet whitespaceAndNewlineCharacterSet]];
    if (trimmed.length == 0) {
        if (error) {
            *error = [NSError errorWithDomain:@"com.pockettask.objc" code:1001 userInfo:@{NSLocalizedDescriptionKey: @"Title rỗng"}];
        }
        return nil;
    }
    return trimmed;
}

@end
```

```swift
// Gọi từ Swift tự động thành `throws`
func cleanTaskTitle(from raw: String) throws -> String {
    try ObjCSecurityHelper.normalizeTaskTitle(raw)
}
```

### 4.2 Câu hỏi Obj-C nền tảng hay gặp

- **Property attributes:** `strong`, `weak`, `copy` (dùng cho `NSString`, `NSArray`, block để tránh bị bản mutable sửa lén), `assign` (kiểu số nguyên). `atomic` chỉ khóa từng lần get/set, **không** làm cả object an toàn đa luồng.
- **Nhắn tin cho `nil`:** Không crash, chỉ trả về `0` hoặc `nil`.
- **Block:** Muốn sửa biến bên ngoài thì gắn `__block`; tránh retain cycle bằng `weakSelf`/`strongSelf`.
- **`@autoreleasepool`:** Dùng trong vòng lặp lớn để dọn bớt object tạm ngay lập tức, đỡ tràn RAM.

---

## 5. UI Engineering: SwiftUI & UIKit

### 5.1 SwiftUI: Ai là chủ món đồ?

- **`@State`:** Đồ riêng nhỏ lẻ của view này (bật tắt popup, text tạm).
- **`@Binding`:** Con mượn quyền sửa state của cha.
- **`@StateObject`:** View tự tạo và giữ ViewModel lần đầu — vẽ lại `body` cũng không bị reset.
- **`@ObservedObject`:** ViewModel do cha truyền xuống — con chỉ nhìn và bind, đừng tự `init` trong `body`.
- **`@Observable` (iOS 17+):** Theo dõi sát tới từng property mà `body` thật sự đọc → giảm hẳn số lần vẽ lại thừa.
- **Layout 3 bước (thương lượng cha–con):** Cha đề nghị kích thước → Con tự chọn lấy bao nhiêu → Cha đặt vị trí.
- **Downsample ảnh:** Đừng tải ảnh 12MP vào RAM rồi mới thu nhỏ bằng `.frame`. Hãy giải nén đúng bằng kích thước hiển thị ngay từ đầu bằng `ImageIO`.

```swift
import ImageIO
import UIKit

enum ImageDownsampler {
    static func downsample(data: Data, maxPixelSize: CGFloat) -> UIImage? {
        let options: [CFString: Any] = [kCGImageSourceShouldCache: false]
        guard let source = CGImageSourceCreateWithData(data as CFData, options as CFDictionary) else {
            return nil
        }

        let downsampleOptions: [CFString: Any] = [
            kCGImageSourceCreateThumbnailFromImageAlways: true,
            kCGImageSourceShouldCacheImmediately: true,
            kCGImageSourceCreateThumbnailWithTransform: true,
            kCGImageSourceThumbnailMaxPixelSize: maxPixelSize
        ]

        guard let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, downsampleOptions as CFDictionary) else {
            return nil
        }
        return UIImage(cgImage: cgImage)
    }
}
```

### 5.2 UIKit: Vẫn rất quan trọng

- **Auto Layout:** `contentHuggingPriority` (chống bị kéo giãn), `contentCompressionResistancePriority` (chống bị ép co), `intrinsicContentSize` (kích thước tự thân của label/button).
- **Modern Collection:** `CompositionalLayout` + `DiffableDataSource` giúp cập nhật list mượt và hết cảnh crash lệch index.
- **Vòng đời ViewController:** `loadView` → `viewDidLoad` → `viewWillAppear` → `viewIsAppearing` → `viewDidLayoutSubviews` → `viewDidAppear` → `viewWillDisappear` → `viewDidDisappear` → `deinit`.
- **`frame` vs `bounds`:** `frame` tính theo tọa độ màn cha; `bounds` tính theo hệ tọa độ của chính view đó.
- **`setNeedsLayout` vs `layoutIfNeeded`:** Hẹn chu kỳ vẽ tới / ép sắp xếp lại ngay lập tức.
- **Cell reuse:** Nhớ dọn dữ liệu cũ trong `prepareForReuse` và hủy request ảnh cũ để tránh ảnh nhảy lung tung khi cuộn nhanh.

### 5.3 SwiftUI: Màn hình tìm kiếm mẫu + bọc UIKit

```swift
import SwiftUI

@MainActor @Observable
final class TaskScreenModel {
    private(set) var tasks: [TaskItem] = []
    private(set) var errorMessage: String?
    var query = ""
    private let repository: any TaskRepository

    init(repository: any TaskRepository) { self.repository = repository }

    func search() async {
        let trimmed = query.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty else {
            errorMessage = nil
            tasks = []
            return
        }

        do {
            try await Task.sleep(for: .milliseconds(350))   // chờ user ngừng gõ
            try Task.checkCancellation()
            tasks = try await repository.fetchTasks(query: trimmed)
            errorMessage = nil
        } catch is CancellationError {                      // từ khóa đã đổi
        } catch let error as URLError where error.code == .cancelled {
        } catch {
            errorMessage = error.localizedDescription
        }
    }
}

struct TaskListScreen: View {
    @State private var model: TaskScreenModel

    init(repository: any TaskRepository) {
        _model = State(initialValue: TaskScreenModel(repository: repository))
    }

    var body: some View {
        @Bindable var model = model
        NavigationStack {
            List(model.tasks) { task in
                NavigationLink(task.title, value: task.id)
            }
            .overlay {
                if let message = model.errorMessage {
                    ContentUnavailableView(message, systemImage: "wifi.slash")
                }
            }
            .navigationTitle("PocketTask")
            .navigationDestination(for: UUID.self) { id in Text(id.uuidString) }
            .searchable(text: $model.query)
            .task(id: model.query) { await model.search() }  // tự hủy lần tìm trước
        }
    }
}
```

```swift
import SwiftUI
import UIKit

struct SearchBar: UIViewRepresentable {
    @Binding var text: String

    func makeCoordinator() -> Coordinator { Coordinator(text: $text) }

    func makeUIView(context: Context) -> UISearchBar {
        let bar = UISearchBar()
        bar.delegate = context.coordinator
        return bar
    }

    func updateUIView(_ bar: UISearchBar, context: Context) {
        context.coordinator.text = $text
        if bar.text != text { bar.text = text }
    }

    final class Coordinator: NSObject, UISearchBarDelegate {
        var text: Binding<String>
        init(text: Binding<String>) { self.text = text }
        func searchBar(_ searchBar: UISearchBar, textDidChange searchText: String) {
            text.wrappedValue = searchText
        }
    }
}
```

### 5.4 UIKit: Coordinator + Diffable Data Source

```swift
import UIKit

final class TaskListViewController: UIViewController, UICollectionViewDelegate {
    private enum Section { case main }

    var onSelect: ((TaskItem) -> Void)?
    private let repository: any TaskRepository
    private var tasksByID: [UUID: TaskItem] = [:]
    private var loadTask: Task<Void, Never>?
    private var dataSource: UICollectionViewDiffableDataSource<Section, UUID>!
    private lazy var collectionView = UICollectionView(
        frame: .zero,
        collectionViewLayout: UICollectionViewCompositionalLayout.list(
            using: .init(appearance: .insetGrouped))
    )

    init(repository: any TaskRepository) {
        self.repository = repository
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { fatalError("Không dùng storyboard") }

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "PocketTask"
        view.addSubview(collectionView)
        collectionView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            collectionView.topAnchor.constraint(equalTo: view.topAnchor),
            collectionView.bottomAnchor.constraint(equalTo: view.bottomAnchor),
            collectionView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            collectionView.trailingAnchor.constraint(equalTo: view.trailingAnchor)
        ])
        collectionView.delegate = self
        configureDataSource()
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        loadTask?.cancel()
        loadTask = Task { [weak self, repository] in
            guard let tasks = try? await repository.fetchTasks(query: ""),
                  !Task.isCancelled else { return }
            self?.apply(tasks)
        }
    }

    private func configureDataSource() {
        let registration = UICollectionView.CellRegistration<UICollectionViewListCell, UUID> {
            [weak self] cell, _, id in
            guard let task = self?.tasksByID[id] else { return }
            var content = cell.defaultContentConfiguration()
            content.text = task.title
            cell.contentConfiguration = content
            cell.accessories = task.isCompleted ? [.checkmark()] : []
        }
        dataSource = UICollectionViewDiffableDataSource(collectionView: collectionView) {
            collectionView, indexPath, id in
            collectionView.dequeueConfiguredReusableCell(
                using: registration, for: indexPath, item: id)
        }
    }

    private func apply(_ tasks: [TaskItem]) {
        tasksByID = Dictionary(uniqueKeysWithValues: tasks.map { ($0.id, $0) })
        let existing = Set(dataSource.snapshot().itemIdentifiers)
        var snapshot = NSDiffableDataSourceSnapshot<Section, UUID>()
        snapshot.appendSections([.main])
        snapshot.appendItems(tasks.map(\.id))
        snapshot.reconfigureItems(tasks.map(\.id).filter(existing.contains))
        dataSource.apply(snapshot)
    }

    func collectionView(_ collectionView: UICollectionView,
                        didSelectItemAt indexPath: IndexPath) {
        collectionView.deselectItem(at: indexPath, animated: true)
        guard let id = dataSource.itemIdentifier(for: indexPath),
              let task = tasksByID[id] else { return }
        onSelect?(task)
    }

    deinit { loadTask?.cancel() }
}

@MainActor
final class AppCoordinator {
    private let navigationController: UINavigationController
    private let repository: any TaskRepository

    init(navigationController: UINavigationController, repository: any TaskRepository) {
        self.navigationController = navigationController
        self.repository = repository
    }

    func start() {
        let list = TaskListViewController(repository: repository)
        list.onSelect = { [weak self] task in self?.showDetail(task) }
        navigationController.setViewControllers([list], animated: false)
    }

    private func showDetail(_ task: TaskItem) {
        let detail = UIViewController()
        detail.title = task.title
        detail.view.backgroundColor = .systemBackground
        navigationController.pushViewController(detail, animated: true)
    }
}
```

---

## 6. Architecture, Patterns & Dependency Injection

**Hình dung:** Kiến trúc đơn giản là **phân vai rõ ràng** để một file không phải gánh cả vẽ UI, gọi mạng lẫn chuyển màn hình.

- **View:** Chỉ vẽ giao diện và chuyển thao tác của user.
- **ViewModel:** Giữ state màn hình, gọi UseCase/Repository. Không biết gì tới `UINavigationController`.
- **Coordinator:** Người dẫn đường — quyết định bấm nút thì đẩy màn nào tiếp theo.
- **Dependency Injection (DI):** Đừng tự tạo `APIService()` bên trong ViewModel. Hãy truyền qua `init(repository:)` để lúc viết test thay bằng đồ giả dễ dàng.

```swift
@MainActor
final class TaskListViewModel: ObservableObject {
    @Published private(set) var tasks: [TaskItem] = []
    @Published private(set) var isLoading = false
    @Published var errorMessage: String?

    private let repository: any TaskRepository
    private var latestRequest = UUID()

    init(repository: any TaskRepository) {
        self.repository = repository
    }

    func load(query: String = "") async {
        let request = UUID()
        latestRequest = request
        isLoading = true
        errorMessage = nil
        defer { if request == latestRequest { isLoading = false } }

        do {
            let items = try await repository.fetchTasks(query: query)
            guard request == latestRequest else { return }   // bỏ kết quả của request cũ
            tasks = items
        } catch is CancellationError {
        } catch let error as URLError where error.code == .cancelled {
        } catch {
            guard request == latestRequest else { return }
            errorMessage = (error as? LocalizedError)?.errorDescription
                ?? "Không thể tải danh sách công việc."
        }
    }
}
```

**So sánh nhanh các pattern:** MVC nhanh nhưng Controller dễ phình; MVVM dễ test hơn; Clean tách rõ luật chơi nghiệp vụ nhưng nhiều file; TCA chặt chẽ một chiều nhưng khó làm quen; VIPER chia cực nhỏ cho app UIKit lớn.

---

## 7. Data Persistence: Lưu ở đâu cho đúng?

**Hình dung:** Không có một cái kho nào hợp cho mọi món đồ. Cài đặt bật/tắt thì để `UserDefaults`, token bí mật thì cất vào két `Keychain`, còn danh sách hàng nghìn task có tìm kiếm thì phải dùng database thật (`SwiftData` / `Core Data` / `Realm`).

| Giải pháp | Hợp với | Lưu ý khi phỏng vấn |
| --- | --- | --- |
| `UserDefaults` | Flag nhỏ, setting, đã xem onboarding | Đọc/ghi cả file plist; **cấm** lưu list lớn hay token |
| `SwiftData` | App SwiftUI hiện đại (iOS 17+) | `@Model`, `ModelActor` cho tác vụ nền |
| `Core Data` | App có quan hệ phức tạp, lịch sử lâu đời | `perform` trên background context, migration cẩn thận |
| `Realm` | Dự án cũ đang dùng sẵn | Object gắn chặt với thread. *Atlas Device Sync đã ngừng từ 30/09/2025*, DB local vẫn dùng bình thường |

**Offline-first (sự thật nằm ở máy trước):** User thao tác xong là ghi ngay vào DB local + xếp một phiếu chờ vào `OutboxQueue`. Có mạng thì worker đẩy lên server lần lượt; nếu gửi lại lỡ trùng thì nhờ `Idempotency-Key` server biết bỏ qua.

### 7.1 Một hợp đồng chung cho cả 3 DB

```swift
protocol TaskStore: Sendable {
    func add(title: String) async throws -> TaskItem
    func fetch(keyword: String) async throws -> [TaskItem]
    func update(_ item: TaskItem) async throws
    func delete(id: UUID) async throws
}

enum StoreError: Error { case notFound }
```

### 7.2 SwiftData

```swift
import Foundation
import SwiftData

@Model
final class TaskEntity {
    @Attribute(.unique) var id: UUID
    var title: String
    var isCompleted: Bool
    var updatedAt: Date

    init(id: UUID = UUID(), title: String, isCompleted: Bool = false, updatedAt: Date = .now) {
        self.id = id
        self.title = title
        self.isCompleted = isCompleted
        self.updatedAt = updatedAt
    }

    var item: TaskItem {
        TaskItem(id: id, title: title, isCompleted: isCompleted, updatedAt: updatedAt)
    }
}

@ModelActor
actor SwiftDataTaskStore: TaskStore {
    func add(title: String) throws -> TaskItem {
        let entity = TaskEntity(title: title)
        modelContext.insert(entity)
        try modelContext.save()
        return entity.item
    }

    func fetch(keyword: String) throws -> [TaskItem] {
        var descriptor = FetchDescriptor<TaskEntity>(
            sortBy: [SortDescriptor(\.updatedAt, order: .reverse)])
        if !keyword.isEmpty {
            descriptor.predicate = #Predicate { $0.title.localizedStandardContains(keyword) }
        }
        return try modelContext.fetch(descriptor).map(\.item)
    }

    func update(_ item: TaskItem) throws {
        let entity = try find(item.id)
        entity.title = item.title
        entity.isCompleted = item.isCompleted
        entity.updatedAt = .now
        try modelContext.save()
    }

    func delete(id: UUID) throws {
        modelContext.delete(try find(id))
        try modelContext.save()
    }

    private func find(_ id: UUID) throws -> TaskEntity {
        var descriptor = FetchDescriptor<TaskEntity>(predicate: #Predicate { $0.id == id })
        descriptor.fetchLimit = 1
        guard let entity = try modelContext.fetch(descriptor).first else {
            throw StoreError.notFound
        }
        return entity
    }
}
```

### 7.3 Core Data

```swift
import CoreData

@objc(TaskMO)
final class TaskMO: NSManagedObject {
    @NSManaged var id: UUID
    @NSManaged var title: String
    @NSManaged var isCompleted: Bool
    @NSManaged var updatedAt: Date

    var item: TaskItem {
        TaskItem(id: id, title: title, isCompleted: isCompleted, updatedAt: updatedAt)
    }
}

final class CoreDataTaskStore: TaskStore, @unchecked Sendable {
    private let container: NSPersistentContainer
    private let context: NSManagedObjectContext

    init(inMemory: Bool = false) {
        container = NSPersistentContainer(name: "PocketTask")
        if inMemory {
            container.persistentStoreDescriptions.first?.url = URL(fileURLWithPath: "/dev/null")
        }
        container.loadPersistentStores { _, error in
            if let error { fatalError("Không mở được store: \(error)") }
        }
        context = container.newBackgroundContext()
        context.mergePolicy = NSMergePolicy.mergeByPropertyObjectTrump
    }

    func add(title: String) async throws -> TaskItem {
        try await context.perform { [context] in
            let task = TaskMO(context: context)
            task.id = UUID()
            task.title = title
            task.isCompleted = false
            task.updatedAt = .now
            try context.save()
            return task.item
        }
    }

    func fetch(keyword: String) async throws -> [TaskItem] {
        try await context.perform { [context] in
            let request = NSFetchRequest<TaskMO>(entityName: "TaskMO")
            if !keyword.isEmpty {
                request.predicate = NSPredicate(format: "title CONTAINS[cd] %@", keyword)
            }
            request.sortDescriptors = [NSSortDescriptor(key: "updatedAt", ascending: false)]
            return try context.fetch(request).map(\.item)
        }
    }

    func update(_ item: TaskItem) async throws {
        try await context.perform { [context] in
            let task = try Self.find(item.id, in: context)
            task.title = item.title
            task.isCompleted = item.isCompleted
            task.updatedAt = .now
            try context.save()
        }
    }

    func delete(id: UUID) async throws {
        try await context.perform { [context] in
            context.delete(try Self.find(id, in: context))
            try context.save()
        }
    }

    private static func find(_ id: UUID, in context: NSManagedObjectContext) throws -> TaskMO {
        let request = NSFetchRequest<TaskMO>(entityName: "TaskMO")
        request.predicate = NSPredicate(format: "id == %@", id as CVarArg)
        request.fetchLimit = 1
        guard let task = try context.fetch(request).first else { throw StoreError.notFound }
        return task
    }
}
```

### 7.4 Realm

```swift
import Foundation
import RealmSwift

final class TaskObject: Object {
    @Persisted(primaryKey: true) var id: UUID
    @Persisted var title: String = ""
    @Persisted var isCompleted: Bool = false
    @Persisted var updatedAt: Date = Date()

    convenience init(title: String) {
        self.init()
        self.id = UUID()
        self.title = title
    }

    var item: TaskItem {
        TaskItem(id: id, title: title, isCompleted: isCompleted, updatedAt: updatedAt)
    }
}

actor RealmTaskStore: TaskStore {
    private let configuration: Realm.Configuration

    init(configuration: Realm.Configuration = .init(schemaVersion: 1)) {
        self.configuration = configuration
    }

    private func openRealm() async throws -> Realm {
        try await Realm(configuration: configuration, actor: self)
    }

    func add(title: String) async throws -> TaskItem {
        let realm = try await openRealm()
        let task = TaskObject(title: title)
        try await realm.asyncWrite { realm.add(task) }
        return task.item
    }

    func fetch(keyword: String) async throws -> [TaskItem] {
        let realm = try await openRealm()
        var results = realm.objects(TaskObject.self)
        if !keyword.isEmpty {
            results = results.where {
                $0.title.contains(keyword, options: [.caseInsensitive, .diacriticInsensitive])
            }
        }
        return results.sorted(by: \.updatedAt, ascending: false).map(\.item)
    }

    func update(_ item: TaskItem) async throws {
        let realm = try await openRealm()
        guard let task = realm.object(ofType: TaskObject.self, forPrimaryKey: item.id) else {
            throw StoreError.notFound
        }
        try await realm.asyncWrite {
            task.title = item.title
            task.isCompleted = item.isCompleted
            task.updatedAt = Date()
        }
    }

    func delete(id: UUID) async throws {
        let realm = try await openRealm()
        guard let task = realm.object(ofType: TaskObject.self, forPrimaryKey: id) else {
            throw StoreError.notFound
        }
        try await realm.asyncWrite { realm.delete(task) }
    }
}
```

---

## 8. Networking, Security & Keychain

- **Tách tầng rõ:** `Endpoint` (địa chỉ, method, header) → `APIClient` → `DTO` (giống JSON server) map sang `Domain` (sạch sẽ cho UI dùng).
- **HTTP nhớ nhanh:** `401` chưa đăng nhập / hết token; `403` không có quyền; `409` đụng dữ liệu; `429` gọi nhanh quá; `5xx` server đang mệt. **Bẫy:** `URLSession` không tự throw lỗi khi gặp 4xx/5xx — bạn phải tự kiểm tra `statusCode`.
- **Keychain (két sắt của iOS):** Nơi chuẩn để lưu `accessToken` và `refreshToken`.

```swift
import Security
import Foundation

final class KeychainStore: Sendable {
    private let service = "com.pockettask.auth"

    func save(_ data: Data, account: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account
        ]

        let attributes: [String: Any] = [
            kSecValueData as String: data,
            kSecAttrAccessible as String: kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly
        ]

        let status = SecItemUpdate(query as CFDictionary, attributes as CFDictionary)
        if status == errSecItemNotFound {
            var addQuery = query
            addQuery.merge(attributes) { _, new in new }
            let addStatus = SecItemAdd(addQuery as CFDictionary, nil)
            guard addStatus == errSecSuccess else { throw KeychainError.unhandled(addStatus) }
        } else if status != errSecSuccess {
            throw KeychainError.unhandled(status)
        }
    }

    func read(account: String) throws -> Data? {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account,
            kSecReturnData as String: true,
            kSecMatchLimit as String: kSecMatchLimitOne
        ]

        var item: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &item)
        if status == errSecItemNotFound { return nil }
        guard status == errSecSuccess else { throw KeychainError.unhandled(status) }
        return item as? Data
    }

    func delete(account: String) throws {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: account
        ]
        let status = SecItemDelete(query as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else {
            throw KeychainError.unhandled(status)
        }
    }

    enum KeychainError: Error { case unhandled(OSStatus) }
}
```

---

## 9. Reactive: Combine & RxSwift

**Hình dung:** Reactive là nhìn mọi sự kiện (gõ phím, bấm nút, API trả về) như một **dòng sông dữ liệu** chảy qua thời gian. Thay vì lồng callback như tổ chim, bạn đặt các "lưới lọc" (`debounce`, `removeDuplicates`, `combineLatest`) ngay trên dòng sông đó.

| Muốn làm gì? | Combine | RxSwift |
| --- | --- | --- |
| Chờ ngừng gõ | `debounce(for:scheduler:)` | `debounce` |
| Bỏ từ trùng | `removeDuplicates()` | `distinctUntilChanged()` |
| Hủy request cũ | `map` + `switchToLatest()` | `flatMapLatest` |
| Gộp giá trị mới nhất | `CombineLatest` | `combineLatest` |
| Ghép cặp theo thứ tự | `Zip` | `zip` |
| Về main vẽ UI | `receive(on: .main)` | `Driver` / `observe(on: MainScheduler)` |

```swift
import Combine
import Foundation

@MainActor
final class CombineTaskSearchViewModel: ObservableObject {
    @Published var query = ""
    @Published private(set) var results: [TaskItem] = []
    @Published private(set) var errorMessage: String?

    private var cancellables = Set<AnyCancellable>()
    private var searchTask: Task<Void, Never>?
    private let repository: any TaskRepository

    init(repository: any TaskRepository) {
        self.repository = repository
        $query
            .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
            .debounce(for: .milliseconds(350), scheduler: DispatchQueue.main)
            .removeDuplicates()
            .sink { [weak self] text in self?.search(text) }
            .store(in: &cancellables)
    }

    private func search(_ text: String) {
        searchTask?.cancel()                       // hủy thật request đang bay
        errorMessage = nil
        guard !text.isEmpty else { results = []; return }
        searchTask = Task { [weak self, repository] in
            do {
                let items = try await repository.fetchTasks(query: text)
                try Task.checkCancellation()
                self?.results = items
            } catch {
                guard !Task.isCancelled else { return }
                self?.errorMessage = "Tìm kiếm thất bại."
            }
        }
    }

    deinit { searchTask?.cancel() }
}
```

**Bẫy PV:** 3 kịch bản gọi 2 API (`Profile` & `Tasks`):
1. **Song song, đợi cả hai:** `async let` / `Zip`.
2. **Tuần tự (2 cần kết quả của 1):** `await` nối tiếp / `flatMap`.
3. **1 lỗi nhưng 2 vẫn hiện:** Tách 2 `Task` riêng hoặc bọc lỗi bằng `Result`/`catch` để lỗi ở nhánh 1 không giết cả luồng.

---

## 10. Bảo mật ứng dụng (Chống soi API, lộ key & reverse)

**Hình dung:** Thay vì chỉ tin "tờ giấy tờ tùy thân" (chứng chỉ SSL) do hệ thống chấp nhận, **SPKI Pinning** giúp app nhớ thêm **dấu vân tay khóa công khai** của server. Nếu có proxy lạ (Proxyman/Charles) đứng giữa giả mạo, vân tay bị lệch → app cắt kết nối ngay.

### 10.1 Cách đơn giản nhất (iOS 14+): Khai báo trong `Info.plist`

```xml
<key>NSAppTransportSecurity</key>
<dict>
  <key>NSPinnedDomains</key>
  <dict>
    <key>api.pockettask.app</key>
    <dict>
      <key>NSPinnedLeafIdentities</key>
      <array>
        <dict><key>SPKI-SHA256-BASE64</key><string>PIN_HIEN_TAI</string></dict>
        <dict><key>SPKI-SHA256-BASE64</key><string>PIN_DU_PHONG</string></dict>
      </array>
    </dict>
  </dict>
</dict>
```

*Mẹo sống còn:* Luôn chuẩn bị sẵn **pin dự phòng** (`PIN_DU_PHONG`), nếu không khi server đổi certificate là toàn bộ app ngoài thị trường bị khóa cứng.

### 10.2 Tự kiểm tra trong code (`PinningDelegate`)

```swift
import CryptoKit
import Foundation
import Security

final class PinningDelegate: NSObject, URLSessionDelegate, Sendable {
    private let host: String
    private let spkiPinsSHA256Base64: Set<String>

    init(host: String, spkiPinsSHA256Base64: Set<String>) {
        self.host = host
        self.spkiPinsSHA256Base64 = spkiPinsSHA256Base64
    }

    func urlSession(
        _ session: URLSession,
        didReceive challenge: URLAuthenticationChallenge
    ) async -> (URLSession.AuthChallengeDisposition, URLCredential?) {
        let space = challenge.protectionSpace
        guard space.authenticationMethod == NSURLAuthenticationMethodServerTrust,
              space.host == host,
              let trust = space.serverTrust else {
            return (.performDefaultHandling, nil)
        }

        var trustError: CFError?
        guard SecTrustEvaluateWithError(trust, &trustError), trustError == nil else {
            return (.cancelAuthenticationChallenge, nil)
        }

        guard let chain = SecTrustCopyCertificateChain(trust) as? [SecCertificate],
              let leaf = chain.first,
              let key = SecCertificateCopyKey(leaf),
              let spkiData = Self.extractSPKIData(from: key) else {
            return (.cancelAuthenticationChallenge, nil)
        }

        let pin = Data(SHA256.hash(data: spkiData)).base64EncodedString()
        return spkiPinsSHA256Base64.contains(pin)
            ? (.useCredential, URLCredential(trust: trust))
            : (.cancelAuthenticationChallenge, nil)
    }

    private static func extractSPKIData(from key: SecKey) -> Data? {
        guard let attributes = SecKeyCopyAttributes(key) as? [CFString: Any],
              let rawKey = SecKeyCopyExternalRepresentation(key, nil) as Data?,
              let keyType = attributes[kSecAttrKeyType] as? CFString else {
            return nil
        }

        let header: [UInt8]?
        switch keyType {
        case kSecAttrKeyTypeECSECPrimeRandom:
            let keySize = attributes[kSecAttrKeySizeInBits] as? Int ?? 0
            header = keySize == 256 ? [
                0x30, 0x59, 0x30, 0x13, 0x06, 0x07, 0x2A, 0x86,
                0x48, 0xCE, 0x3D, 0x02, 0x01, 0x06, 0x08, 0x2A,
                0x86, 0x48, 0xCE, 0x3D, 0x03, 0x01, 0x07, 0x03, 0x42, 0x00
            ] : nil
        case kSecAttrKeyTypeRSA:
            let keySize = attributes[kSecAttrKeySizeInBits] as? Int ?? 0
            header = keySize == 2048 ? [
                0x30, 0x82, 0x01, 0x22, 0x30, 0x0D, 0x06, 0x09,
                0x2A, 0x86, 0x48, 0x86, 0xF7, 0x0D, 0x01, 0x01,
                0x01, 0x05, 0x00, 0x03, 0x82, 0x01, 0x0F, 0x00
            ] : nil
        default:
            header = nil
        }

        guard let header else { return nil }
        var spki = Data(header)
        spki.append(rawKey)
        return spki
    }
}
```

### 10.3 Nguyên tắc vàng về bí mật

- **Đừng bao giờ tin app giấu được key:** Mọi thứ biên dịch vào binary (kể cả `.xcconfig` hay `--dart-define`) đều móc ra được. `.xcconfig` chỉ giúp không commit key lên Git. Secret thật (AI key, payment key) **phải nằm ở Backend**.
- **Phòng thủ nhiều lớp:** App Attest (`DeviceCheck`), token sống ngắn, che màn hình khi vào background, phát hiện proxy/jailbreak chỉ là lớp bổ sung — không thay thế kiểm tra ở server.

---

## 11. Flutter & Dart (Cross-Platform)

### 11.1 Bản chất cần nhớ

- **`async` không tạo thread mới:** Dart chạy trên 1 event loop. Muốn bóc JSON siêu nặng không đơ UI thì phải đẩy sang **`Isolate`** (vùng nhớ tách biệt, nói chuyện qua message).
- **3 cây:** `Widget` (bản thiết kế bất biến) → `Element` (giữ vị trí và `State`) → `RenderObject` (tính toán và vẽ).
- **BLoC:** Event vào → Logic xử lý → State mới ra. Dùng `droppable()` cho nút submit/refresh để khỏi bấm đúp, `restartable()` cho search để bỏ kết quả cũ.
- **Bẫy:** Sau `await` nhớ kiểm tra `mounted` trước khi dùng `context` hoặc gọi `setState`. Đừng sửa trực tiếp list cũ rồi emit lại vì BLoC so sánh `==` sẽ tưởng không có gì thay đổi.

### 11.2 Code mẫu cốt lõi: `TaskListBloc`

```dart
import 'dart:async';
import 'package:bloc_concurrency/bloc_concurrency.dart';
import 'package:equatable/equatable.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:stream_transform/stream_transform.dart';

EventTransformer<E> debounceRestartable<E>(Duration duration) =>
    (events, mapper) =>
        restartable<E>().call(events.debounce(duration), mapper);

class TaskListBloc extends Bloc<TaskListEvent, TaskListState> {
  TaskListBloc(this._repository) : super(const TaskListState()) {
    on<TasksStarted>((_, emit) => _load(emit, state.query));
    on<TasksRefreshed>(_onRefreshed, transformer: droppable());
    on<QueryChanged>(
      (event, emit) => _load(emit, event.query),
      transformer: debounceRestartable(const Duration(milliseconds: 350)),
    );
    on<TaskToggled>(_onToggled, transformer: sequential());
  }

  final TaskRepository _repository;

  Future<void> _load(
    Emitter<TaskListState> emit,
    String query, {
    bool refresh = false,
  }) async {
    emit(state.copyWith(status: TaskListStatus.loading, query: query));
    try {
      final tasks = await _repository.search(query, refresh: refresh);
      if (emit.isDone) return;
      emit(state.copyWith(status: TaskListStatus.success, tasks: tasks));
    } on Failure catch (failure) {
      if (emit.isDone) return;
      emit(state.copyWith(
        status: TaskListStatus.failure,
        error: failure.message,
      ));
    }
  }

  Future<void> _onRefreshed(TasksRefreshed event, Emitter<TaskListState> emit) async {
    try {
      await _load(emit, state.query, refresh: true);
    } finally {
      event.completer?.complete();
    }
  }

  Future<void> _onToggled(TaskToggled event, Emitter<TaskListState> emit) async {
    final index = state.tasks.indexWhere((t) => t.id == event.id);
    if (index < 0) return;
    final done = !state.tasks[index].done;

    List<TaskItem> withDone(bool value) => state.tasks
        .map((t) => t.id == event.id ? t.copyWith(done: value) : t)
        .toList();

    emit(state.copyWith(tasks: withDone(done))); // cập nhật UI trước cho mượt
    try {
      await _repository.setDone(event.id, done);
    } on Failure catch (failure) {
      // lỗi thì hoàn tác đúng item này
      emit(state.copyWith(tasks: withDone(!done), error: failure.message));
    }
  }
}
```

### 11.3 Nối cầu iOS (`MethodChannel`)

```swift
let channel = FlutterMethodChannel(name: "com.pockettask/security",
                                   binaryMessenger: messenger)
channel.setMethodCallHandler { call, result in
    switch call.method {
    case "isDebuggerAttached": result(ObjCSecurityHelper.isDebuggerAttached())
    default: result(FlutterMethodNotImplemented)
    }
}
```

---

## 12. AI-Driven Productivity & CLI Fluency

**Hình dung:** Coi AI là một **đồng nghiệp gõ code cực nhanh nhưng hay tự tin nhầm**. Bạn là **Tech Lead** giao việc rõ ràng, bắt nó viết test kiểm chứng và tự tay đọc lại `git diff` trước khi duyệt.

- **Không bao giờ đưa cho AI:** API key, certificate, dữ liệu thật của người dùng.
- **Quy trình một task chuẩn:** Nêu rõ lỗi & tiêu chí xong → Cho AI lập kế hoạch trước → Duyệt → Làm từng bước nhỏ → Chạy `./scripts/verify.sh` → Đọc `git diff`.
- **File `CLAUDE.md` / `AGENTS.md`:** Viết sẵn luật kiến trúc và lệnh test để agent khỏi đoán mò.

### CLI hay dùng nhất

```bash
# Simulator & thiết bị
xcrun simctl list devices available
xcrun simctl boot "<tên simulator>"
xcrun simctl openurl booted "pockettask://tasks/123"
xcrun simctl io booted screenshot shot.png

# Build & test
xcodebuild test -scheme PocketTask -destination 'platform=iOS Simulator,name=<tên>' | xcbeautify
swift build && swift test

# Git cứu nguy & làm nhanh
git add -p
git bisect start <bad> <good>
git reflog
git worktree add ../hotfix release/1.4.0
gh pr create --fill && gh pr checks
```

---

## 13. Testing, Instruments, CI/CD & Production Debug

- **Testing:** Mock qua protocol để test nhanh, không phụ thuộc mạng. Kiểm tra cả case happy path, `401` refresh 1 lần, offline và cancel task.
- **Instruments ("bác sĩ hiệu năng"):**
  - **Leaks / Memory Graph:** Bắt quả tang màn hình đóng rồi mà vẫn nằm lì trong RAM.
  - **Time Profiler / Hangs:** Soi xem main thread đang kẹt việc nặng nào làm app giật.
- **CI/CD & Crash:** Fastlane / GitHub Actions → build/test → archive & signing → TestFlight + đẩy dSYM lên Crashlytics để đọc được tên hàm khi crash.

```swift
import Testing
@testable import PocketTask

struct StubRepository: TaskRepository {
    let result: Result<[TaskItem], AppError>
    func fetchTasks(query: String) async throws -> [TaskItem] { try result.get() }
    func toggleTask(id: UUID) async throws -> TaskItem { throw AppError.offline }
}

@MainActor
@Test func loadShowsErrorWhenOffline() async {
    let viewModel = TaskListViewModel(repository: StubRepository(result: .failure(.offline)))
    await viewModel.load()
    #expect(viewModel.errorMessage == AppError.offline.errorDescription)
    #expect(viewModel.isLoading == false)
}
```

---

## 14. PV thực chiến: HR, Behavior & STAR

- **Giới thiệu 60–90s:** Số năm làm iOS + domain từng làm + 2 dòng tech chính (SwiftUI/UIKit/Obj-C/Flutter) + 1 dự án tâm đắc + kết nối AI/CLI giúp ship nhanh và an toàn.
- **Kể chuyện theo STAR:** **S**ituation (bối cảnh) → **T**ask (việc cần làm) → **A**ction (bạn đã làm gì cụ thể) → **R**esult (kết quả đo được). Chuẩn bị 5 chuyện: bug khó nhất, làm end-to-end, bất đồng quan điểm, trễ deadline, tối ưu hiệu năng.
- **Khi bị hỏi "Không có AI bạn làm được không?":** Trả lời thẳng: *AI giúp tăng tốc viết boilerplate/test, còn thiết kế, đọc diff, debug và chịu trách nhiệm cuối cùng là việc của em.*

---

## 15. Checklist phỏng vấn nhanh

- [ ] `struct` vs `class`, CoW, `weak` vs `unowned`, static/dynamic dispatch
- [ ] `actor` reentrancy, single-flight refresh token, `Task` cancellation
- [ ] Objective-C runtime (`SEL`/`IMP`), bridging `NSError **`, `@autoreleasepool`
- [ ] SwiftUI (`@StateObject` vs `@Observable`), layout 3 bước, downsample ảnh
- [ ] UIKit lifecycle, `frame` vs `bounds`, `DiffableDataSource`, Coordinator
- [ ] MVVM + DI + SwiftData/Core Data/Realm + Keychain + Offline-first outbox
- [ ] Combine/RxSwift (`debounce`, `flatMapLatest`, 3 kịch bản gọi 2 API)
- [ ] SPKI pinning + backup key, secret để ở backend, App Attest
- [ ] Flutter (`Isolate`, BLoC `droppable`/`restartable`, `MethodChannel`)
- [ ] Quy trình AI + CLI (`verify.sh`, `xcrun simctl`, `git bisect`)

---

## 16. System Design iOS: Sync, Deep Link, Push & StoreKit 2

1. **Hỏi rõ bài toán:** Quy mô user, có cần offline không, realtime tới mức nào?
2. **Vẽ các lớp:** UI → ViewModel → UseCase → Repository → (Local DB, API).
3. **Model & Sync:** Tạo ID ở client, đồng bộ bằng `version`/cursor và `OutboxQueue` kèm `Idempotency-Key`. *Đừng tin tuyệt đối `updatedAt` trên máy user vì họ có thể chỉnh giờ sai.*
4. **Push & Background:** Silent push không đảm bảo chắc chắn sẽ tới; `BGTaskScheduler` do iOS tự quyết lúc nào chạy.
5. **StoreKit 2:** Lắng nghe `Transaction.updates`, check `currentEntitlements`, gửi JWS lên server verify, cấp quyền xong mới gọi `transaction.finish()`.

---

## 17. Câu hỏi thực chiến & đáp án mẫu (`PocketTask`)

| Cấp độ | Câu hỏi | Đáp án 1 câu dễ nhớ |
| --- | --- | --- |
| Cơ bản | `weak` khác `unowned`? | `weak` tự về `nil` an toàn; `unowned` không Optional, lỡ chết rồi mà gọi là crash |
| Cơ bản | `frame` khác `bounds`? | `frame` nhìn theo màn cha; `bounds` nhìn theo chính view đó |
| Middle | `@StateObject` khác `@ObservedObject`? | `@StateObject` tự tạo và sở hữu; `@ObservedObject` chỉ mượn từ ngoài |
| Middle | `Task {}` có chạy nền không? | Không chắc — nó kế thừa actor chỗ gọi; tạo trong `@MainActor` vẫn chạy trên main giữa các `await` |
| Senior | `actor` có hết sạch race không? | Chặn được data race, nhưng không chặn logic race sau `await` (reentrancy) |
| Senior | Làm sao giảm giật list có ảnh? | Downsample ảnh đúng kích thước hiển thị, hủy tải khi cell cuộn mất, đo bằng Time Profiler |
| Senior | Certificate hết hạn khi đang pin? | Phải có backup pin và kế hoạch rotate từ trước |

---

## 18. Live coding & thuật toán

**Quy trình:** Hỏi rõ input/edge case → nói ý tưởng & Big-O → code → tự chạy nhẩm bằng tay. Luyện không dùng AI.

```swift
// Two Sum: O(n)
func twoSum(_ nums: [Int], _ target: Int) -> (Int, Int)? {
    var seen: [Int: Int] = [:]
    for (i, n) in nums.enumerated() {
        if let j = seen[target - n] { return (j, i) }
        seen[n] = i
    }
    return nil
}

// Ngoặc hợp lệ: O(n)
func isValid(_ s: String) -> Bool {
    let pairs: [Character: Character] = [")": "(", "]": "[", "}": "{"]
    var stack: [Character] = []
    for c in s {
        if let open = pairs[c] {
            if stack.popLast() != open { return false }
        } else {
            stack.append(c)
        }
    }
    return stack.isEmpty
}

// Binary search: O(log n)
func binarySearch(_ a: [Int], _ target: Int) -> Int? {
    var low = 0, high = a.count - 1
    while low <= high {
        let mid = low + (high - low) / 2
        if a[mid] == target { return mid }
        if a[mid] < target { low = mid + 1 } else { high = mid - 1 }
    }
    return nil
}
```

### LRU Cache (get/put O(1))

```swift
final class LRUCache<Key: Hashable, Value> {
    private final class Node {
        let key: Key
        var value: Value
        weak var prev: Node?
        var next: Node?
        init(key: Key, value: Value) { self.key = key; self.value = value }
    }

    private let capacity: Int
    private var map: [Key: Node] = [:]
    private var head: Node?
    private var tail: Node?

    init(capacity: Int) { self.capacity = max(1, capacity) }

    func get(_ key: Key) -> Value? {
        guard let node = map[key] else { return nil }
        remove(node)
        insertAtHead(node)
        return node.value
    }

    func put(_ key: Key, _ value: Value) {
        if let node = map[key] {
            node.value = value
            remove(node)
            insertAtHead(node)
            return
        }
        if map.count == capacity, let last = tail {
            remove(last)
            map[last.key] = nil
        }
        let node = Node(key: key, value: value)
        map[key] = node
        insertAtHead(node)
    }

    private func remove(_ node: Node) {
        let prev = node.prev, next = node.next
        if let prev { prev.next = next } else { head = next }
        if let next { next.prev = prev } else { tail = prev }
        node.prev = nil
        node.next = nil
    }

    private func insertAtHead(_ node: Node) {
        node.next = head
        head?.prev = node
        head = node
        if tail == nil { tail = node }
    }
}
```

---

## 19. Phát hành, chất lượng & quyền riêng tư

- **Signing:** Certificate, provisioning profile, entitlement, bundle ID; TestFlight nội bộ/bên ngoài; phased release.
- **App Review:** Có nút xóa tài khoản trong app, tuân thủ mua hàng số, mô tả rõ lý do xin quyền (`NS...UsageDescription`).
- **Privacy:** `PrivacyInfo.xcprivacy` (khai báo lý do dùng API như `UserDefaults`), App Tracking Transparency.
- **Chất lượng UX:** VoiceOver, Dynamic Type, String Catalog (đa ngôn ngữ).

---

## 20. Lộ trình ôn 7 ngày

| Ngày | Đọc mục | Tự code không AI |
| --- | --- | --- |
| 1 | Mục 2 | Two Sum, ngoặc hợp lệ |
| 2 | Mục 3 | Refresh token bằng `actor` |
| 3 | Mục 5 | List + search debounce |
| 4 | Mục 6, 7, 8 | `APIClient` generic, LRU Cache |
| 5 | Mục 9, 13 | Viết 3 unit test |
| 6 | Mục 16, 19 | Vẽ system design trong 30 phút |
| 7 | Mục 14, 17 | Mock interview, kể STAR thành tiếng |

*Mục 4 (Obj-C), 10 (Bảo mật), 11 (Flutter): ưu tiên đọc kỹ nếu JD có yêu cầu trực tiếp.*