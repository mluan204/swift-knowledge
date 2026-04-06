# Swift Cheat Sheet

## 1) Biến, hằng, kiểu dữ liệu

### `let` vs `var`

- `let`: hằng số, không đổi giá trị sau khi gán.
- `var`: biến, có thể đổi giá trị.

```swift
let appName = "MoniqTap"
var count = 0
count += 1
```

### Kiểu dữ liệu phổ biến

- Số: `Int`, `Double`, `Float`
- Chuỗi/ký tự: `String`, `Character`
- Bool: `Bool`
- Collection: `Array`, `Set`, `Dictionary`
- Optional: `T?`

```swift
let age: Int = 25
let price: Double = 99.9
let isPremium: Bool = true
```

### Type inference và type annotation

- Swift tự suy luận kiểu.
- Dùng annotation khi cần rõ ràng hoặc tránh mơ hồ.

```swift
let name = "A"        // inferred String
let score: Double = 9 // explicit Double
```

---

## 2) Optional và xử lý nil

### Optional là gì

- `String?` nghĩa là có thể chứa `String` hoặc `nil`.

### Unwrap an toàn

#### `if let`

```swift
let text: String? = "Hello"
if let value = text {
    print(value)
}
```

#### `guard let`

```swift
func printName(_ name: String?) {
    guard let name else { return }
    print(name)
}
```

#### Nil coalescing `??`

```swift
let nickname: String? = nil
let displayName = nickname ?? "Guest"
```

#### Optional chaining `?.`

```swift
struct User { var profile: Profile? }
struct Profile { var city: String }

let city = user.profile?.city
```

#### Force unwrap `!` (hạn chế dùng)

```swift
let value: Int? = 5
print(value!) // crash nếu nil
```

---

## 3) Control flow

### `if`, `else if`, `else`

```swift
if score >= 8 {
    print("Good")
} else {
    print("Try harder")
}
```

### `switch`

- Mạnh hơn nhiều ngôn ngữ khác: hỗ trợ pattern matching, range, tuple.
- Bắt buộc exhaustiveness.

```swift
switch point {
case (0, 0):
    print("Origin")
case (let x, 0):
    print("On X: \(x)")
case (0, let y):
    print("On Y: \(y)")
default:
    print("Somewhere else")
}
```

### Vòng lặp

```swift
for i in 0..<5 { print(i) }       // 0,1,2,3,4
for i in 0...5 { print(i) }       // 0,1,2,3,4,5
while condition { }
repeat { } while condition
```

---

## 4) Collection đầy đủ (Array/Set/Dictionary)

## `Array`

```swift
var nums = [1, 2, 3]
nums.append(4)
nums.insert(0, at: 0)
nums.remove(at: 2)
```

### Các hàm rất quan trọng

#### `map`

- Biến đổi từng phần tử, giữ nguyên số lượng phần tử.

```swift
let doubled = [1, 2, 3].map { $0 * 2 } // [2,4,6]
```

#### `compactMap`

- Biến đổi + loại bỏ `nil`.

```swift
let values = ["1", "x", "3"].compactMap(Int.init) // [1,3]
```

#### `flatMap` (collection)

- Làm phẳng mảng lồng nhau.

```swift
let nested = [[1,2], [3,4]]
let flat = nested.flatMap { $0 } // [1,2,3,4]
```

#### `filter`

- Lọc phần tử theo điều kiện.

```swift
let evens = [1,2,3,4,5].filter { $0 % 2 == 0 } // [2,4]
```

#### `reduce`

- Gom toàn bộ collection thành một giá trị.

```swift
let sum = [1,2,3,4].reduce(0, +) // 10
```

#### `sorted` / `sort`

- `sorted`: trả về mảng mới.
- `sort`: sắp xếp tại chỗ.

```swift
let asc = [3,1,2].sorted() // [1,2,3]
var arr = [3,1,2]; arr.sort(by: >) // [3,2,1]
```

#### `first(where:)`

- Lấy phần tử đầu tiên thỏa điều kiện.

```swift
let firstBig = [1,3,7,2].first(where: { $0 > 5 }) // 7
```

#### `contains(where:)`

```swift
let hasEven = [1,3,5,6].contains(where: { $0 % 2 == 0 }) // true
```

#### `allSatisfy`

```swift
let allPositive = [1,2,3].allSatisfy { $0 > 0 } // true
```

#### `enumerated()`

- Trả về `(offset, element)` để có index + value.

```swift
for (index, value) in ["A","B","C"].enumerated() {
    print(index, value)
}
```

#### `zip`

```swift
for (name, score) in zip(["A","B"], [8,9]) {
    print(name, score)
}
```

## `Set`

- Không trùng lặp, thao tác membership nhanh.

```swift
var tags: Set<String> = ["swift", "ios"]
tags.insert("swiftui")
let hasSwift = tags.contains("swift")
```

## `Dictionary`

```swift
var user = ["name": "Lenovo", "role": "dev"]
user["role"] = "senior dev"
let role = user["role"] // Optional("senior dev")
```

---

## 5) Function, closure

### Function cơ bản

```swift
func add(_ a: Int, _ b: Int) -> Int {
    a + b
}
```

### Argument label

```swift
func greet(person name: String) -> String {
    "Hello \(name)"
}
greet(person: "An")
```

### `inout`

```swift
func increment(_ value: inout Int) { value += 1 }
var x = 1
increment(&x)
```

### Closure syntax

```swift
let numbers = [1,2,3]
let result = numbers.map { $0 * 2 }
```

### Capture list

```swift
class VM {
    var onDone: (() -> Void)?
    func load() {
        service.fetch { [weak self] in
            self?.onDone?()
        }
    }
}
```

---

## 6) Struct, Class, Enum, Protocol

## `struct`

- Value type (copy semantics), ưu tiên dùng mặc định.

```swift
struct Car {
    var model: String
}
```

## `class`

- Reference type (shared reference), phù hợp object cần identity/lifecycle.

```swift
class AudioPlayer {
    var isPlaying = false
}
```

## `enum`

- Mô hình trạng thái đóng.

```swift
enum LoadState {
    case idle
    case loading
    case loaded([String])
    case failed(Error)
}
```

### Enum raw value

```swift
enum Tab: String {
    case home, map, settings
}
```

### Enum associated value

```swift
enum APIResult {
    case success(data: Data)
    case failure(message: String)
}
```

## `protocol`

- Mô tả hành vi, tách implementation.

```swift
protocol UserRepository {
    func fetchUsers() async throws -> [User]
}
```

### Protocol extension

```swift
extension UserRepository {
    func fetchFirstUser() async throws -> User? {
        try await fetchUsers().first
    }
}
```

---

## 7) OOP và memory management

### Kế thừa và `override`

```swift
class Animal { func sound() {} }
class Dog: Animal {
    override func sound() { print("Woof") }
}
```

### `final`

- Chặn kế thừa/override, giúp tối ưu hiệu năng.

### ARC: `strong`, `weak`, `unowned`

- `weak`: optional, auto nil khi object giải phóng.
- `unowned`: non-optional, crash nếu đối tượng đã dealloc.

```swift
class A { weak var b: B? }
class B { var a: A? }
```

---

## 8) Error handling

### Định nghĩa lỗi

```swift
enum APIError: Error {
    case invalidURL
    case unauthorized
    case unknown
}
```

### Ném và bắt lỗi

```swift
func load() throws { throw APIError.unknown }

do {
    try load()
} catch {
    print(error)
}
```

### `Result`

```swift
func parse() -> Result<Int, Error> {
    .success(10)
}
```

---

## 9) Generics & where clause

```swift
func swapValues<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}
```

```swift
func unique<T: Hashable>(_ items: [T]) -> [T] {
    Array(Set(items))
}
```

```swift
func printAll<C: Collection>(_ c: C) where C.Element: CustomStringConvertible {
    c.forEach { print($0.description) }
}
```

---

## 10) Property wrapper phổ biến

## Swift thuần

### `lazy`

```swift
lazy var formatter: DateFormatter = {
    let f = DateFormatter()
    f.dateStyle = .short
    return f
}()
```

### `computed property`

```swift
var fullName: String { firstName + " " + lastName }
```

### `property observer` (`willSet`/`didSet`)

```swift
var volume: Int = 0 {
    didSet { print("Volume = \(volume)") }
}
```

## SwiftUI wrappers

- `@State`: state cục bộ View.
- `@Binding`: binding 2 chiều.
- `@StateObject`: View sở hữu object.
- `@ObservedObject`: View quan sát object truyền vào.
- `@EnvironmentObject`: object chia sẻ toàn cây.
- `@Environment`: lấy value từ environment.
- `@FocusState`: điều khiển focus.
- `@AppStorage`: bridge UserDefaults.
- `@SceneStorage`: lưu state theo scene.

## Observation framework

- `@Observable`: tự động phát hiện thay đổi property.
- `@ObservationIgnored`: bỏ qua property không cần observe (cache, cancellable,...).

---

## 11) SwiftUI cơ bản

### View structure

```swift
struct ContentView: View {
    var body: some View {
        Text("Hello")
    }
}
```

### Layout

- `VStack`, `HStack`, `ZStack`
- `Spacer`, `padding`, `frame`, `alignment`
- `ScrollView`, `LazyVStack`, `LazyHStack`, `Grid`

### Danh sách

- `List`, `ForEach`, `Section`

### Điều hướng

- `NavigationStack`
- `NavigationLink`
- `navigationDestination`
- `.sheet`, `.fullScreenCover`, `.popover`

### Lifecycle & side effects

- `.onAppear`, `.onDisappear`
- `.task`
- `.onChange(of:)`
- `.onReceive(...)`

### Animation

```swift
withAnimation(.easeInOut) {
    isExpanded.toggle()
}
```

### Preview

```swift
#Preview {
    ContentView()
}
```

---

## 12) Concurrency (async/await, MainActor, Task)

### `async` / `await`

```swift
func loadUsers() async throws -> [User] { ... }
let users = try await loadUsers()
```

### `Task`

```swift
Task {
    let users = try await loadUsers()
    print(users.count)
}
```

### `@MainActor`

- Đảm bảo cập nhật UI và state UI trên main thread.

```swift
@MainActor
final class HomeViewModel { }
```

### `MainActor.run`

```swift
await MainActor.run {
    self.state = .loaded
}
```

### `async let`

```swift
async let a = fetchProfile()
async let b = fetchPosts()
let (profile, posts) = try await (a, b)
```

### Cancellation

```swift
if Task.isCancelled { return }
try await Task.sleep(nanoseconds: 500_000_000)
```

### Bridge callback sang async

```swift
func pickImage() async -> UIImage? {
    await withCheckedContinuation { continuation in
        // callback -> continuation.resume(returning:)
    }
}
```

### `DispatchQueue` (legacy/GCD)

- Vẫn dùng khi làm việc với API cũ, timer cũ, queue thủ công.

```swift
DispatchQueue.main.async {
    self.title = "Done"
}
DispatchQueue.global(qos: .userInitiated).async {
    // heavy work
}
```

---

## 13) Combine cheat sheet

### Thành phần chính

- `Publisher`: nguồn phát dữ liệu theo thời gian.
- `Subscriber`: nơi nhận dữ liệu.
- `Subject`: publisher chủ động phát (`send`).

### Subject phổ biến

- `PassthroughSubject<Output, Failure>`
- `CurrentValueSubject<Output, Failure>`

```swift
let subject = PassthroughSubject<String, Never>()
subject.send("Hello")
```

### Operator phổ biến

- `map`, `compactMap`, `filter`
- `removeDuplicates`
- `debounce`, `throttle`
- `flatMap`, `switchToLatest`
- `receive(on:)`, `subscribe(on:)`
- `combineLatest`, `merge`, `zip`
- `catch`, `retry`
- `eraseToAnyPublisher`

```swift
searchTextSubject
    .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
    .removeDuplicates()
    .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
    .sink { text in
        print(text)
    }
    .store(in: &cancellables)
```

### `AnyCancellable`

```swift
var cancellables = Set<AnyCancellable>()
```

---

## 14) Codable và networking cơ bản

### Codable model

```swift
struct UserDTO: Codable {
    let id: Int
    let fullName: String

    enum CodingKeys: String, CodingKey {
        case id
        case fullName = "full_name"
    }
}
```

### Decode JSON

```swift
let user = try JSONDecoder().decode(UserDTO.self, from: data)
```

### URLSession async

```swift
let (data, response) = try await URLSession.shared.data(from: url)
```

---

## 15) Core Data khái niệm nền tảng

- `NSPersistentContainer`: tạo stack Core Data.
- `NSManagedObjectContext`: context thao tác object.
- `NSManagedObject`: object đại diện record.
- `NSFetchRequest`: truy vấn dữ liệu.
- `save()`: lưu thay đổi context.
- Merge policy, background context để ghi dữ liệu lớn.

---

## 16) Access control và module

- `open`: module khác có thể kế thừa/override.
- `public`: module khác truy cập được.
- `internal` (mặc định): trong module.
- `fileprivate`: trong file.
- `private`: trong phạm vi khai báo.

---

## 17) Keywords quan trọng nên nắm

- `mutating`: cho phép method của `struct` sửa `self`.
- `defer`: luôn chạy trước khi thoát scope.
- `typealias`: đặt bí danh kiểu.
- `associatedtype`: generic trong protocol.
- `Self`, `self`, `super`.
- `some` (opaque type), `any` (existential protocol).

```swift
defer { print("cleanup") }
```

---

## 18) Best practices ngắn gọn

- Ưu tiên `struct` trước, dùng `class` khi cần identity/lifecycle.
- Tránh force unwrap `!` trừ khi chắc chắn tuyệt đối.
- Tách business logic khỏi View (đưa vào ViewModel/service).
- UI/state UI cập nhật trên main actor.
- Tránh retain cycle trong closure (`[weak self]`).
- Dùng `guard` để giảm nesting.
- Dùng protocol để test và DI dễ hơn.
- Đặt tên rõ nghĩa theo Swift API Design Guidelines.

---

## 19) Mẫu code mini tổng hợp

```swift
import SwiftUI
import Combine

@MainActor
@Observable
final class DemoViewModel {
    var query = ""
    var items: [String] = []

    @ObservationIgnored
    private var cancellables = Set<AnyCancellable>()

    let querySubject = PassthroughSubject<String, Never>()

    init() {
        querySubject
            .debounce(for: .milliseconds(250), scheduler: DispatchQueue.main)
            .removeDuplicates()
            .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
            .sink { [weak self] value in
                guard let self else { return }
                self.items = ["Swift", "SwiftUI", "Combine"]
                    .filter { $0.localizedCaseInsensitiveContains(value) }
            }
            .store(in: &cancellables)
    }

    func search(_ text: String) {
        query = text
        querySubject.send(text)
    }
}

struct DemoView: View {
    @State private var vm = DemoViewModel()

    var body: some View {
        VStack {
            TextField("Search", text: Binding(
                get: { vm.query },
                set: { vm.search($0) }
            ))
            .textFieldStyle(.roundedBorder)

            List {
                ForEach(Array(vm.items.enumerated()), id: \.offset) { index, value in
                    Text("\(index + 1). \(value)")
                }
            }
        }
        .padding()
    }
}
```

---

## 20) Lộ trình học nhanh (gợi ý)

1. Swift cơ bản: biến, optional, function, enum, protocol.
2. Collection APIs: map/compactMap/filter/reduce/sorted/enumerated.
3. OOP + memory + error handling.
4. SwiftUI layout + state wrappers.
5. Concurrency (`async/await`, `@MainActor`, `Task`).
6. Combine operators và quản lý subscription.
7. Networking + Codable + Data layer (Core Data).

Tài liệu này đủ để dùng như nền tảng cho hầu hết app iOS theo MVVM + SwiftUI + Combine/Observation.

---

## 21) Giải thích sâu theo từng syntax cốt lõi

Phần này bổ sung theo kiểu "đọc là dùng được": mục đích, khi nào dùng, tránh lỗi gì.

### 21.1 `guard` (rất quan trọng)

#### Dùng để làm gì

- Thoát sớm khi điều kiện không đạt (early exit).
- Giảm lồng `if` nhiều tầng, code dễ đọc hơn.

#### Quy tắc bắt buộc

- Bên trong `else` của `guard` phải thoát scope hiện tại: `return`, `throw`, `break`, `continue`, `fatalError`.

#### Mẫu chuẩn

```swift
func submit(email: String?) {
    guard let email, !email.isEmpty else {
        return
    }
    // Từ đây email chắc chắn có giá trị
    print(email)
}
```

#### Khi nào chọn `guard` thay vì `if let`

- Chọn `guard` khi điều kiện là "đi tiếp hay dừng".
- Chọn `if let` khi bạn chỉ cần xử lý một nhánh nhỏ rồi vẫn tiếp tục logic chính.

#### Lỗi thường gặp

- Viết `guard` nhưng không thoát trong `else`.
- Lạm dụng `guard` quá nhiều trong 1 hàm dài làm khó theo dõi. Tách hàm nhỏ nếu cần.

---

### 21.2 Collection APIs chi tiết (map/compactMap/filter/sort/first/enumerated)

### `map`

- Biến đổi từng phần tử 1-1.
- Số lượng phần tử đầu ra = đầu vào.

```swift
let names = ["an", "binh"]
let upper = names.map { $0.uppercased() } // ["AN", "BINH"]
```

### `compactMap`

- Dùng khi phép biến đổi có thể trả `nil`.
- Tự động bỏ các `nil`.

```swift
let raw = ["10", "x", "20"]
let ints = raw.compactMap(Int.init) // [10, 20]
```

### `filter`

- Giữ lại phần tử thỏa điều kiện.

```swift
let nums = [1, 2, 3, 4, 5]
let odd = nums.filter { $0 % 2 == 1 } // [1,3,5]
```

### `sorted` vs `sort`

- `sorted()`: trả bản sao đã sắp xếp (không đổi mảng gốc).
- `sort()`: sắp xếp trực tiếp mảng gốc (`mutating`).

```swift
let a = [3, 1, 2]
let b = a.sorted() // a vẫn [3,1,2], b là [1,2,3]

var c = [3, 1, 2]
c.sort() // c thành [1,2,3]
```

### `first(where:)`

- Lấy phần tử đầu tiên thỏa điều kiện, trả về Optional.

```swift
let firstAdult = [12, 15, 18, 20].first(where: { $0 >= 18 }) // Optional(18)
```

### `enumerated()`

- Trả chuỗi cặp `(offset, element)`.
- Dùng khi cần index + value.

```swift
for (i, v) in ["A", "B", "C"].enumerated() {
    print(i, v)
}
```

#### Lưu ý quan trọng với `enumerated()`

- `offset` là vị trí trong lần duyệt, không phải lúc nào cũng là "id ổn định" cho UI.
- Nếu dữ liệu thay đổi thứ tự, `offset` có thể đổi. Với UI động, ưu tiên id thực (`item.id`) nếu có.

### Một số hàm nên học cùng nhóm này

- `reduce`: gom thành 1 giá trị.
- `contains(where:)`: kiểm tra tồn tại phần tử thỏa điều kiện.
- `allSatisfy`: kiểm tra mọi phần tử đều thỏa điều kiện.
- `flatMap` (với collection): làm phẳng.

---

### 21.3 Optional nâng cao

#### `if let` vs `guard let`

- `if let`: unwrap cục bộ theo từng nhánh.
- `guard let`: unwrap và dùng tiếp ở toàn bộ scope phía sau.

#### Chaining nhiều Optional

```swift
let city = user?.profile?.address?.city ?? "Unknown"
```

#### Tránh force unwrap

- Chỉ dùng `!` khi chắc chắn 100% không nil (ví dụ outlet đã kết nối đúng lifecycle).

---

### 21.4 `enum` chi tiết

#### Tại sao `enum` mạnh

- Đảm bảo logic đầy đủ qua `switch` (compiler ép xử lý hết case).
- Tránh string "magic values".

#### Raw value

```swift
enum Environment: String {
    case dev, staging, production
}
```

#### Associated value

```swift
enum ScreenState {
    case idle
    case loading
    case loaded(items: [String])
    case failed(message: String)
}
```

#### `switch` với `where`

```swift
switch state {
case .loaded(let items) where items.isEmpty:
    print("empty")
case .loaded(let items):
    print(items.count)
default:
    break
}
```

---

### 21.5 Closure và capture list

#### Khi nào dùng `[weak self]`

- Closure lưu giữ lâu (network callback, timer, Combine sink, async completion).
- Tránh retain cycle giữa object và closure.

```swift
service.fetch { [weak self] result in
    guard let self else { return }
    self.handle(result)
}
```

#### Khi nào không cần `[weak self]`

- Closure thực thi tức thì, không bị giữ lại.
- Hoặc khi bạn chủ động muốn giữ `self` sống đủ lâu.

#### `unowned self`

- Dùng khi chắc chắn `self` luôn còn sống lúc closure chạy.
- Sai sẽ crash.

---

### 21.6 `@MainActor` và `DispatchQueue` (nên chọn cái nào)

#### `@MainActor`

- Cơ chế concurrency hiện đại của Swift.
- Đảm bảo hàm/class chạy trên main actor.
- Rất phù hợp cho ViewModel/UI state.

```swift
@MainActor
final class HomeViewModel {
    var title = ""
    func update() {
        title = "Ready"
    }
}
```

#### `DispatchQueue.main.async`

- API GCD cũ, vẫn hữu ích khi làm việc với thư viện callback cũ.

```swift
DispatchQueue.main.async {
    self.title = "Done"
}
```

#### Quy tắc thực tế

- Code mới ưu tiên `async/await` + `@MainActor`.
- Chỉ dùng `DispatchQueue` khi bridge API cũ hoặc cần queue low-level.

---

### 21.7 `Task`, huỷ tác vụ, và structured concurrency

#### `Task { }`

- Tạo async context từ sync context.

```swift
Task {
    try await viewModel.load()
}
```

#### Huỷ tác vụ

```swift
let task = Task { try await heavyWork() }
task.cancel()
```

#### Kiểm tra huỷ trong tác vụ dài

```swift
for item in items {
    if Task.isCancelled { return }
    process(item)
}
```

#### `async let` cho tác vụ song song

```swift
async let profile = fetchProfile()
async let posts = fetchPosts()
let result = try await (profile, posts)
```

---

### 21.8 Publisher/Combine chi tiết

#### Luồng cơ bản

- Source (`Subject`, `URLSession.DataTaskPublisher`, ...)
- Operators (`map`, `filter`, `debounce`, ...)
- Sink (`sink`, `assign`)
- Lưu vòng đời bằng `AnyCancellable`

```swift
var bag = Set<AnyCancellable>()

subject
    .map { $0.trimmingCharacters(in: .whitespaces) }
    .removeDuplicates()
    .sink { value in
        print(value)
    }
    .store(in: &bag)
```

#### `PassthroughSubject` vs `CurrentValueSubject`

- `PassthroughSubject`: chỉ phát event mới.
- `CurrentValueSubject`: giữ giá trị hiện tại, subscriber mới nhận ngay giá trị đó.

#### `subscribe(on:)` vs `receive(on:)`

- `subscribe(on:)`: quyết định nơi upstream bắt đầu làm việc.
- `receive(on:)`: quyết định nơi downstream nhận kết quả.

---

### 21.9 `@Observable` và `@ObservationIgnored`

#### `@Observable`

- Framework Observation mới (thay dần `ObservableObject` ở code mới).
- Swift tự track property nào bị đọc trong View để cập nhật tối ưu hơn.

```swift
@Observable
final class CounterVM {
    var count = 0
    func inc() { count += 1 }
}
```

#### `@ObservationIgnored`

- Đánh dấu property không cần trigger update UI.
- Dùng cho dependency, logger, cache, cancellables.

```swift
@Observable
final class SearchVM {
    var keyword = ""

    @ObservationIgnored
    private var bag = Set<AnyCancellable>()
}
```

---

### 21.10 SwiftUI wrappers: cách chọn nhanh

- `@State`: dữ liệu nhỏ, local của View.
- `@Binding`: child sửa state của parent.
- `@StateObject`: View tạo và giữ object lần đầu.
- `@ObservedObject`: object được inject từ bên ngoài.
- `@EnvironmentObject`: object dùng xuyên nhiều tầng view.
- `@Environment`: lấy giá trị hệ thống hoặc custom environment key.
- `@FocusState`: điều khiển focus input.
- `@AppStorage`: sync UserDefaults đơn giản với UI.
- `@SceneStorage`: giữ state theo scene (khi app background/restore).

---

### 21.11 `some` vs `any` trong Swift hiện đại

#### `some Protocol`

- Opaque type: trả về "một kiểu cụ thể ẩn danh" tuân thủ protocol.
- Thường dùng ở SwiftUI: `var body: some View`.

#### `any Protocol`

- Existential type: chứa "bất kỳ kiểu nào" tuân thủ protocol.
- Linh hoạt hơn, nhưng có thể tốn overhead runtime.

```swift
func makeView() -> some View { Text("Hi") }
let repo: any UserRepository = RemoteUserRepository()
```

---

### 21.12 `defer`, `mutating`, `inout` (các từ khoá hay thiếu)

#### `defer`

- Luôn chạy khi rời scope (kể cả `throw`/`return`).

```swift
func work() throws {
    lock()
    defer { unlock() }
    // xử lý
}
```

#### `mutating`

- Method của `struct` cần sửa `self`.

```swift
struct Counter {
    var value = 0
    mutating func inc() { value += 1 }
}
```

#### `inout`

- Truyền tham chiếu tạm cho function để sửa biến gốc.

```swift
func reset(_ x: inout Int) { x = 0 }
var score = 10
reset(&score)
```

---

### 21.13 Access control dễ nhớ

- `private`: chỉ trong phạm vi khai báo.
- `fileprivate`: trong cùng file.
- `internal`: mặc định, trong module.
- `public`: module ngoài dùng được.
- `open`: ngoài module dùng + kế thừa/override được.

Quy tắc thực tế:

- Mặc định để `internal`.
- Hạ quyền xuống `private` nếu không cần lộ ra.

---

### 21.14 Lỗi phổ biến khi mới học Swift

- Dùng `!` quá nhiều -> crash runtime.
- Quên lưu `AnyCancellable` -> stream ngừng ngay.
- Dùng `@ObservedObject` thay `@StateObject` ở root view -> object bị tạo lại.
- Cập nhật UI ngoài main actor -> warning/bug race condition.
- Dùng `enumerated().offset` làm id ổn định cho dữ liệu động.
- Viết hàm quá dài, nhiều `if` lồng nhau thay vì `guard` + tách hàm.

---

### 21.15 Mẫu "template tư duy" khi gặp syntax mới

Khi thấy một syntax, tự hỏi 5 câu:

1. Nó giải quyết vấn đề gì?
2. Input/output của nó là gì?
3. Nó có thay đổi dữ liệu gốc hay trả bản sao?
4. Khi nào nên dùng / không nên dùng?
5. Lỗi runtime hoặc memory nào dễ gặp?

Áp dụng 5 câu này sẽ giúp học Swift nhanh và không chỉ nhớ cú pháp.

---

## 23) Định nghĩa chuẩn theo Apple Docs (chuẩn hoá thuật ngữ)

Phần này ghi theo định nghĩa gốc trong tài liệu Apple/Swift chính thức, diễn giải ngắn gọn bằng tiếng Việt.

### 23.1 `inout` là gì?

Theo _The Swift Programming Language_ (Functions - In-Out Parameters):

- Mặc định tham số hàm là hằng số.
- Nếu muốn hàm sửa giá trị tham số và giữ kết quả sau khi gọi hàm, dùng `inout`.
- Giá trị được truyền vào, sửa trong hàm, rồi ghi ngược ra biến gốc.
- Khi gọi phải dùng tiền tố `&`.

```swift
func swapTwoInts(_ a: inout Int, _ b: inout Int) {
    let t = a
    a = b
    b = t
}

var x = 1
var y = 2
swapTwoInts(&x, &y)
```

Lưu ý chuẩn:

- Chỉ truyền `var` (không truyền literal/`let`).
- Tham số `inout` không có default value.
- Tham số variadic không được đánh dấu `inout`.

### 23.2 `guard` là gì?

Theo _The Swift Programming Language_ (Control Flow - Early Exit):

- `guard` dùng để yêu cầu điều kiện phải đúng thì code phía sau mới chạy.
- `guard` luôn có `else`.
- Nhánh `else` phải thoát scope hiện tại (`return`, `throw`, `break`, `continue`, hoặc hàm không return như `fatalError`).
- Biến bind trong `guard let` có hiệu lực cho phần còn lại của scope.

```swift
func greet(person: [String: String]) {
    guard let name = person["name"] else { return }
    print("Hello \(name)")
}
```

### 23.3 `@State` là gì?

Theo Apple SwiftUI docs (`State`):

- `@State` là property wrapper đọc/ghi một giá trị do SwiftUI quản lý.
- Dùng làm source of truth cục bộ cho một view hierarchy.
- Khi giá trị đổi, SwiftUI cập nhật các phần UI phụ thuộc giá trị đó.
- Nên khai báo `private`.

```swift
@State private var isPlaying = false
```

### 23.4 `@Binding` là gì?

Theo Apple SwiftUI docs (`Binding`):

- `@Binding` là property wrapper đọc/ghi một giá trị được sở hữu ở nơi khác.
- Tạo kết nối 2 chiều giữa UI con và source of truth (thường là `@State` của cha).
- Truyền binding bằng ký hiệu `$`.

```swift
struct Child: View {
    @Binding var isOn: Bool
    var body: some View { Toggle("On", isOn: $isOn) }
}
```

### 23.5 `ObservableObject` là gì?

Theo Apple Combine docs (`ObservableObject`):

- Là kiểu object có publisher phát ra trước khi object thay đổi (`objectWillChange`).
- Thường đi cùng `@Published` để SwiftUI biết lúc nào cần invalidate view.

```swift
final class VM: ObservableObject {
    @Published var title = ""
}
```

### 23.6 `@Published` là gì?

Theo Apple Combine docs (`Published`):

- Property wrapper tạo publisher cho property.
- Truy cập publisher qua `$property`.
- Publishing xảy ra ở `willSet` (subscriber nhận giá trị mới trước khi property set xong).
- Chỉ dùng cho `class` (class constrained).

### 23.7 `@StateObject` vs `@ObservedObject`

Theo Apple SwiftUI docs:

- `@StateObject`: view **khởi tạo và sở hữu vòng đời** observable object.
- `@ObservedObject`: view **nhận từ bên ngoài** và subscribe thay đổi.

Quy tắc dùng nhanh:

- Root/container tạo VM -> `@StateObject`
- Subview nhận VM -> `@ObservedObject`

### 23.8 `@MainActor` là gì?

Theo Apple Swift docs (`MainActor`):

- `MainActor` là global actor singleton có executor tương đương main dispatch queue.
- Dùng để đảm bảo code UI/state UI chạy đúng luồng chính.

```swift
@MainActor
final class HomeViewModel { }
```

### 23.9 `Task` là gì?

Theo Apple Swift docs (`Task`):

- `Task` là một đơn vị công việc bất đồng bộ.
- Task có thể chạy ngay sau khi tạo.
- Có thể `await task.value`, `cancel()`, kiểm tra `Task.isCancelled`.
- Task vẫn chạy dù bạn không giữ reference.

```swift
let t = Task { try await fetchData() }
let value = try await t.value
```

### 23.10 `DispatchQueue` là gì?

Theo Apple Dispatch docs (`DispatchQueue`):

- Đối tượng quản lý thực thi task theo kiểu serial hoặc concurrent.
- Hàng đợi là FIFO.
- `main` queue gắn với main thread.
- `sync` trên main queue từ main thread gây deadlock.

```swift
DispatchQueue.main.async {
    // update UI
}
```

### 23.11 `Publisher` là gì?

Theo Apple Combine docs (`Publisher`):

- Protocol mô tả kiểu có thể truyền chuỗi giá trị theo thời gian.
- Publisher gửi giá trị tới Subscriber.
- Chuỗi thường gồm: source -> operators -> subscriber.

```swift
let c = [1,2,3].publisher
    .filter { $0 % 2 == 1 }
    .sink { print($0) }
```

### 23.12 `@Observable` là gì?

Theo Apple Observation docs:

- `Observable` là protocol cho kiểu phát thông báo khi data đổi.
- Cách đúng để bật observation là dùng macro `@Observable`, không chỉ tự conform protocol.

```swift
@Observable
final class Counter {
    var value = 0
}
```

### 23.13 `@ObservationIgnored` là gì?

Theo Apple Observation docs (`ObservationIgnored()`):

- Macro tắt tracking observation cho một property.
- Dùng khi property không nên kích hoạt cập nhật quan sát (ví dụ cache, cancellables, logger, service reference).

```swift
@Observable
final class SearchVM {
    var query = ""
    @ObservationIgnored private var cache: [String] = []
}
```

### 23.14 Nguồn tài liệu gốc

- Swift Book (official):
  - In-Out Parameters: `swift-book/LanguageGuide/Functions`
  - Early Exit (`guard`): `swift-book/LanguageGuide/ControlFlow`
- Apple Developer Docs:
  - `SwiftUI/State`, `SwiftUI/Binding`, `SwiftUI/StateObject`, `SwiftUI/ObservedObject`
  - `Combine/ObservableObject`, `Combine/Published`, `Combine/Publisher`
  - `Swift/MainActor`, `Swift/Task`
  - `Dispatch/DispatchQueue`
  - `Observation/Observable`, `Observation/ObservationIgnored()`

---

## 24) Canonical format cứng (bản chi tiết để dạy intern)

Mục này dùng **một format cố định** cho tất cả khái niệm:

1. **Định nghĩa chuẩn**
2. **Cú pháp**
3. **Cơ chế hoạt động**
4. **Khi dùng**
5. **Không dùng khi**
6. **Pitfalls thường gặp**
7. **Ví dụ đúng**
8. **Ví dụ sai**
9. **Checklist review**

### 24.1 `inout`

**1) Định nghĩa chuẩn**  
`inout` cho phép hàm sửa giá trị tham số và ghi ngược ra biến gốc sau khi hàm kết thúc.

**2) Cú pháp**

```swift
func update(_ value: inout Int) { value += 1 }
var x = 10
update(&x)
```

**3) Cơ chế hoạt động**  
Giá trị được truyền vào, sửa trong hàm, rồi ghi trả lại (copy-in/copy-out theo mô hình ngữ nghĩa).

**4) Khi dùng**

- Muốn function thay đổi trực tiếp biến truyền vào.
- Tránh phải return tuple hoặc return giá trị mới cho thao tác mutate đơn giản.

**5) Không dùng khi**

- Có thể biểu diễn rõ ràng bằng return value.
- API cần thuần hàm (functional), dễ test side-effect-free.

**6) Pitfalls thường gặp**

- Truyền `let` hoặc literal -> lỗi compile.
- Dùng `inout` quá mức làm khó đọc side effect.

**7) Ví dụ đúng**

```swift
func clamp(_ value: inout Int, min: Int, max: Int) {
    if value < min { value = min }
    if value > max { value = max }
}
```

**8) Ví dụ sai**

```swift
let a = 10
// clamp(&a, min: 0, max: 100) // Sai: a là hằng số
```

**9) Checklist review**

- Có thực sự cần mutate từ trong hàm không?
- Tham số truyền vào là `var`?
- Side effect đã rõ tên hàm chưa (`update`, `mutate`, `swap`)?

---

### 24.2 `guard`

**1) Định nghĩa chuẩn**  
`guard` là kiểm tra điều kiện bắt buộc (requirement) để tiếp tục; nếu fail phải thoát scope hiện tại.

**2) Cú pháp**

```swift
guard condition else {
    return
}
```

**3) Cơ chế hoạt động**  
Nếu condition đúng -> chạy tiếp sau `guard`; nếu sai -> chạy `else` và thoát bằng control transfer.

**4) Khi dùng**

- Validate input đầu hàm.
- Optional binding cần dùng xuyên suốt phần còn lại.

**5) Không dùng khi**

- Chỉ cần rẽ nhánh nhỏ, không phải điều kiện bắt buộc.

**6) Pitfalls thường gặp**

- Không thoát scope trong `else` (sai compile).
- Chuỗi `guard` quá dài trong hàm lớn (nên tách hàm con).

**7) Ví dụ đúng**

```swift
func submit(email: String?) {
    guard let email, email.contains("@") else { return }
    print("Submit \(email)")
}
```

**8) Ví dụ sai**

```swift
func f(_ x: Int?) {
    // guard let x else { print("nil") } // Sai: thiếu return/throw/break/continue
}
```

**9) Checklist review**

- Điều kiện là “must-have” hay chỉ “nice-to-have”?
- `else` có thoát scope chưa?
- Biến unwrap có cần dùng xuyên phần còn lại không?

---

### 24.3 Optional (`?`, `!`, `if let`, `guard let`, `??`)

**1) Định nghĩa chuẩn**  
Optional biểu diễn “có thể có giá trị hoặc nil”.

**2) Cú pháp**

```swift
var name: String?
let display = name ?? "Guest"
```

**3) Cơ chế hoạt động**  
Compiler buộc xử lý nil trước khi truy cập giá trị thật -> tăng an toàn runtime.

**4) Khi dùng**

- Dữ liệu có thể thiếu: API field, user input, lookup.

**5) Không dùng khi**

- Giá trị chắc chắn luôn tồn tại theo domain rule.

**6) Pitfalls thường gặp**

- Lạm dụng force unwrap `!` gây crash.
- Double optional khó đọc (`String??`).

**7) Ví dụ đúng**

```swift
if let token = authToken {
    callAPI(token: token)
}
```

**8) Ví dụ sai**

```swift
let token: String? = nil
// callAPI(token: token!) // Crash
```

**9) Checklist review**

- Có thể thay `!` bằng `guard let`/`if let` không?
- Default `??` có hợp lý business không?

---

### 24.4 `@State`

**1) Định nghĩa chuẩn**  
Property wrapper cho giá trị do SwiftUI quản lý, dùng như source of truth cục bộ trong view hierarchy.

**2) Cú pháp**

```swift
@State private var isOn = false
```

**3) Cơ chế hoạt động**  
Khi giá trị đổi, SwiftUI invalidate phần body phụ thuộc state đó và render lại.

**4) Khi dùng**

- State local của một View.
- Value type nhỏ: `Bool`, `Int`, `String`, enum state.

**5) Không dùng khi**

- State dùng xuyên nhiều màn (cân nhắc `EnvironmentObject`/store).
- Object reference kiểu `ObservableObject` cần theo dõi `@Published` (dùng `@StateObject`).

**6) Pitfalls thường gặp**

- Không `private` -> dễ xung đột init của SwiftUI.
- Khởi tạo state có side effect nặng.

**7) Ví dụ đúng**

```swift
struct CounterView: View {
    @State private var count = 0
    var body: some View {
        Button("Count: \(count)") { count += 1 }
    }
}
```

**8) Ví dụ sai**

```swift
struct BadView: View {
    @State var count = 0 // Không sai compile, nhưng nên để private
    var body: some View { Text("\(count)") }
}
```

**9) Checklist review**

- State có thật sự local?
- Có nên dùng `@StateObject` thay vì `@State`?

---

### 24.5 `@Binding`

**1) Định nghĩa chuẩn**  
Property wrapper cho kết nối 2 chiều tới source of truth ở nơi khác.

**2) Cú pháp**

```swift
struct Child: View {
    @Binding var text: String
}
```

**3) Cơ chế hoạt động**  
`@Binding` không sở hữu dữ liệu; đọc/ghi trực tiếp vào owner.

**4) Khi dùng**

- Child cần sửa state của parent.

**5) Không dùng khi**

- Child chỉ cần read-only (truyền value thường).

**6) Pitfalls thường gặp**

- Truyền nhầm value thay vì binding (`isOn` vs `$isOn`).
- Logic quá nhiều trong setter custom binding.

**7) Ví dụ đúng**

```swift
Toggle("Enable", isOn: $isEnabled)
```

**8) Ví dụ sai**

```swift
// Toggle("Enable", isOn: isEnabled) // Sai kiểu, thiếu $
```

**9) Checklist review**

- Child có thật sự cần write ngược không?
- Binding được tạo từ nguồn dữ liệu ổn định?

---

### 24.6 `@StateObject` vs `@ObservedObject`

**1) Định nghĩa chuẩn**

- `@StateObject`: view tạo và giữ vòng đời object.
- `@ObservedObject`: view nhận object từ ngoài và subscribe thay đổi.

**2) Cú pháp**

```swift
@StateObject private var vm = HomeVM()
@ObservedObject var vm: HomeVM
```

**3) Cơ chế hoạt động**  
`@StateObject` khởi tạo 1 lần theo identity của view; `@ObservedObject` không giữ ownership.

**4) Khi dùng**

- Root tạo VM -> `@StateObject`.
- Subview nhận VM -> `@ObservedObject`.

**5) Không dùng khi**

- Dùng `@ObservedObject` để tự tạo VM trong view (dễ recreate).

**6) Pitfalls thường gặp**

- VM reset bất ngờ vì dùng wrapper sai.

**7) Ví dụ đúng**

```swift
struct Parent: View {
    @StateObject private var vm = VM()
    var body: some View { Child(vm: vm) }
}
struct Child: View {
    @ObservedObject var vm: VM
    var body: some View { Text(vm.title) }
}
```

**8) Ví dụ sai**

```swift
struct Bad: View {
    @ObservedObject var vm = VM() // Dễ bị lifecycle sai
    var body: some View { Text(vm.title) }
}
```

**9) Checklist review**

- Ai sở hữu lifecycle của VM?
- VM có bị tạo lại khi re-render không?

---

### 24.7 `ObservableObject` + `@Published`

**1) Định nghĩa chuẩn**

- `ObservableObject`: object có publisher `objectWillChange`.
- `@Published`: property wrapper tự phát sự kiện khi property đổi.

**2) Cú pháp**

```swift
final class ProfileVM: ObservableObject {
    @Published var name = ""
}
```

**3) Cơ chế hoạt động**  
Subscriber nhận event trước khi object hoàn tất thay đổi (`willSet` semantics của `@Published`).

**4) Khi dùng**

- Kiến trúc MVVM dùng Combine.

**5) Không dùng khi**

- Chuyển hẳn sang Observation macro (`@Observable`) cho code mới.

**6) Pitfalls thường gặp**

- Quên main thread khi update UI-facing state.
- Nhầm rằng `@Published` dùng được cho struct.

**7) Ví dụ đúng**

```swift
vm.$name
    .removeDuplicates()
    .sink { print($0) }
    .store(in: &bag)
```

**8) Ví dụ sai**

```swift
struct S {
    // @Published var x = 0 // Sai: @Published class-constrained
}
```

**9) Checklist review**

- Type là class chưa?
- Subscription có được giữ bằng `AnyCancellable` chưa?

---

### 24.8 `Publisher`

**1) Định nghĩa chuẩn**  
Protocol mô tả kiểu có thể phát chuỗi giá trị theo thời gian cho `Subscriber`.

**2) Cú pháp**

```swift
let c = [1,2,3].publisher.sink { print($0) }
```

**3) Cơ chế hoạt động**  
Dòng dữ liệu: upstream -> operator chain -> downstream subscriber.

**4) Khi dùng**

- Event stream, search debounce, combine nhiều nguồn state.

**5) Không dùng khi**

- Luồng đơn giản 1-shot có thể async/await dễ hơn.

**6) Pitfalls thường gặp**

- Không giữ cancellable -> pipeline hủy ngay.
- Lạm dụng chain dài khó debug.

**7) Ví dụ đúng**

```swift
subject
    .debounce(for: .milliseconds(300), scheduler: DispatchQueue.main)
    .removeDuplicates()
    .sink { value in print(value) }
    .store(in: &bag)
```

**8) Ví dụ sai**

```swift
subject.sink { _ in } // Sai thực tế: không giữ AnyCancellable
```

**9) Checklist review**

- Có yêu cầu time-based operator không?
- Có chắc cần Combine thay vì async sequence?

---

### 24.9 `@MainActor`

**1) Định nghĩa chuẩn**  
Global actor singleton có executor tương đương main dispatch queue.

**2) Cú pháp**

```swift
@MainActor final class VM { }
```

**3) Cơ chế hoạt động**  
Các call vào actor-isolated member được serialize trên main actor.

**4) Khi dùng**

- ViewModel/state liên quan UI.

**5) Không dùng khi**

- Tính toán nặng CPU (nên tách background rồi hop về main khi cần).

**6) Pitfalls thường gặp**

- Đánh dấu toàn bộ service/network là `@MainActor` không cần thiết.
- Hiểu nhầm `@MainActor` là “không bao giờ suspend”.

**7) Ví dụ đúng**

```swift
Task {
    let data = try await repo.load()
    await MainActor.run { self.state = .success(data) }
}
```

**8) Ví dụ sai**

```swift
@MainActor
func heavyLoop() {
    for _ in 0..<50_000_000 { } // Chặn UI
}
```

**9) Checklist review**

- Đoạn này có đụng UI/state UI không?
- Có block main actor quá lâu không?

---

### 24.10 `Task` và cancelation

**1) Định nghĩa chuẩn**  
Đơn vị công việc bất đồng bộ trong Swift Concurrency.

**2) Cú pháp**

```swift
let task = Task { try await doWork() }
task.cancel()
```

**3) Cơ chế hoạt động**  
Task có thể chạy ngay, có `value/result`, hỗ trợ cooperative cancellation.

**4) Khi dùng**

- Gọi async từ context sync (button tap, lifecycle callback).

**5) Không dùng khi**

- Dùng `Task.detached` bừa bãi làm mất actor context.

**6) Pitfalls thường gặp**

- Không kiểm tra `Task.isCancelled` trong task dài.
- Quên hủy task khi view biến mất.

**7) Ví dụ đúng**

```swift
Task {
    try Task.checkCancellation()
    let users = try await api.fetchUsers()
    await MainActor.run { self.users = users }
}
```

**8) Ví dụ sai**

```swift
Task.detached {
    self.title = "X" // Sai ngữ cảnh concurrency và ownership
}
```

**9) Checklist review**

- Task có cần giữ reference để hủy không?
- Có đúng actor context khi mutate state không?

---

### 24.11 `DispatchQueue`

**1) Định nghĩa chuẩn**  
Hàng đợi FIFO để thực thi task serial hoặc concurrent (GCD).

**2) Cú pháp**

```swift
DispatchQueue.global(qos: .userInitiated).async { /* work */ }
DispatchQueue.main.async { /* UI */ }
```

**3) Cơ chế hoạt động**  
`async` trả ngay; `sync` chờ xong rồi mới trả.

**4) Khi dùng**

- Bridge API cũ callback/GCD.

**5) Không dùng khi**

- Code mới có thể dùng async/await rõ ràng hơn.

**6) Pitfalls thường gặp**

- `DispatchQueue.main.sync` từ main thread -> deadlock.
- Tạo quá nhiều queue concurrent riêng.

**7) Ví dụ đúng**

```swift
DispatchQueue.global().async {
    let data = heavyParse()
    DispatchQueue.main.async { self.items = data }
}
```

**8) Ví dụ sai**

```swift
DispatchQueue.main.sync {
    print("deadlock risk")
}
```

**9) Checklist review**

- Có thể thay bằng `Task`/`await` không?
- Có nguy cơ deadlock/switch queue dư thừa không?

---

### 24.12 `@Observable` và `@ObservationIgnored`

**1) Định nghĩa chuẩn**

- `@Observable`: macro bật cơ chế observation type-safe/performance-oriented.
- `@ObservationIgnored`: loại trừ property khỏi theo dõi observation.

**2) Cú pháp**

```swift
@Observable
final class SearchVM {
    var keyword = ""
    @ObservationIgnored private var cache: [String] = []
}
```

**3) Cơ chế hoạt động**  
SwiftUI chỉ re-render khi body đọc property quan sát và property đó đổi.

**4) Khi dùng**

- Codebase iOS mới muốn thay dần `ObservableObject`.

**5) Không dùng khi**

- Còn phụ thuộc mạnh vào Combine-only patterns cũ mà chưa migration.

**6) Pitfalls thường gặp**

- Gắn `@ObservedObject` lên type `@Observable` (không đúng mô hình mới).
- Quên đánh dấu ignored cho property phụ trợ hay đổi thường xuyên.

**7) Ví dụ đúng**

```swift
@Observable
final class CounterVM {
    var count = 0
    func inc() { count += 1 }
}
```

**8) Ví dụ sai**

```swift
@Observable
final class VM: ObservableObject { } // Trộn 2 mô hình không cần thiết
```

**9) Checklist review**

- Team đang dùng mô hình nào: Combine hay Observation?
- Property nào không nên trigger render?

---

### 24.13 `enum` cho UI state

**1) Định nghĩa chuẩn**  
`enum` biểu diễn trạng thái đóng, compiler ép xử lý đủ case.

**2) Cú pháp**

```swift
enum LoadState<T> {
    case idle
    case loading
    case success(T)
    case failure(String)
}
```

**3) Cơ chế hoạt động**  
`switch` exhaustive giúp tránh thiếu nhánh UI.

**4) Khi dùng**

- State machine cho màn hình async.

**5) Không dùng khi**

- Trạng thái quá đơn giản (1 bool đủ dùng và không gây mơ hồ).

**6) Pitfalls thường gặp**

- Dùng nhiều bool tách rời gây trạng thái mâu thuẫn.

**7) Ví dụ đúng**

```swift
switch state {
case .loading: ProgressView()
case .success(let items): List(items, id: \.self) { Text($0) }
case .failure(let msg): Text(msg)
case .idle: EmptyView()
}
```

**8) Ví dụ sai**

```swift
var isLoading = false
var error: String? = "Oops" // Có thể vừa loading vừa error -> mâu thuẫn
```

**9) Checklist review**

- Có trạng thái mâu thuẫn không?
- `switch` đã cover đủ case?

---

### 24.14 `ForEach`, `Identifiable`, `enumerated()`

**1) Định nghĩa chuẩn**  
`ForEach` render danh sách từ dữ liệu; cần id ổn định để diff UI chính xác.

**2) Cú pháp**

```swift
ForEach(items) { item in ... } // item: Identifiable
```

**3) Cơ chế hoạt động**  
SwiftUI dùng id để xác định phần tử cũ/mới khi cập nhật.

**4) Khi dùng**

- Dữ liệu động trong `List`/`VStack`/`LazyVStack`.

**5) Không dùng khi**

- Dùng `offset` làm id cho data reorderable.

**6) Pitfalls thường gặp**

- Dùng `.enumerated()` + `id: \.offset` cho list có insert/delete/reorder.

**7) Ví dụ đúng**

```swift
struct Row: Identifiable { let id: UUID; let name: String }
ForEach(rows) { row in Text(row.name) }
```

**8) Ví dụ sai**

```swift
ForEach(Array(rows.enumerated()), id: \.offset) { _, row in
    Text(row.name)
}
```

**9) Checklist review**

- ID có ổn định theo vòng đời dữ liệu không?
- Có thể dùng domain id thay index không?

---

### 24.15 MVVM thực chiến trong SwiftUI

**1) Định nghĩa chuẩn**  
Phân tách UI (View) và logic trình bày (ViewModel) để dễ test/bảo trì.

**2) Cú pháp (khung)**

```swift
@MainActor
final class HomeVM: ObservableObject {
    @Published var state: LoadState<[Item]> = .idle
    func load() async { ... }
}
```

**3) Cơ chế hoạt động**  
View bind state từ VM; VM xử lý side effect và cập nhật state.

**4) Khi dùng**

- Màn hình có logic data, loading/error/navigation intent.

**5) Không dùng khi**

- View siêu nhỏ, tĩnh, không có state phức tạp.

**6) Pitfalls thường gặp**

- View gọi API trực tiếp.
- VM chứa logic điều hướng UI framework-specific quá nhiều.

**7) Ví dụ đúng**

```swift
struct HomeView: View {
    @StateObject private var vm = HomeVM()
    var body: some View {
        content
            .task { await vm.load() }
    }
}
```

**8) Ví dụ sai**

```swift
struct HomeView: View {
    var body: some View {
        Button("Load") {
            URLSession.shared.dataTask(with: url) { _,_,_ in }.resume()
        }
    }
}
```

**9) Checklist review**

- Side effect ở VM hay View?
- State flow có một chiều, rõ nguồn không?

---

### 24.16 Template cứng để thêm khái niệm mới

Sao chép block dưới khi thêm bất kỳ syntax nào:

```markdown
### [Tên khái niệm]

**1) Định nghĩa chuẩn**
...
**2) Cú pháp**
...
**3) Cơ chế hoạt động**
...
**4) Khi dùng**
...
**5) Không dùng khi**
...
**6) Pitfalls thường gặp**
...
**7) Ví dụ đúng**
...
**8) Ví dụ sai**
...
**9) Checklist review**
...
```

---

## 22) Bổ sung lý thuyết từ roadmap intern (chỉ thêm phần còn thiếu)

Phần này tập trung vào các khái niệm onboarding thường gặp mà các mục trước chưa giải thích rõ.

### 22.1 iOS ecosystem overview

- **App lifecycle tổng quát**: app được khởi tạo, vào foreground/background, có thể bị terminate bởi hệ thống.
- **Framework chính**:
  - `SwiftUI`: dựng UI declarative.
  - `UIKit`: framework UI truyền thống, vẫn dùng nhiều ở dự án cũ.
  - `Foundation`: dữ liệu, date, URL, JSON.
  - `Combine`: reactive stream.
- **Ký và phát hành app**: team/certificate/provisioning profile/App Store Connect.
- **Môi trường chạy**: simulator để phát triển nhanh, device thật để test hiệu năng/quyền truy cập phần cứng.

### 22.2 Xcode overview

- **Project navigator**: quản lý file và target.
- **Target / Build settings / Build phases**: cấu hình app, bundle id, signing, dependency.
- **Scheme**: cấu hình chạy theo môi trường (Debug/Release).
- **Debugger**:
  - Breakpoint
  - Variables view
  - LLDB console (`po`, `p`, `bt`)
- **Instruments**: đo memory, CPU, leaks, animation hitch.
- **Preview + Simulator**: kiểm tra UI nhanh theo nhiều màn hình/chế độ.

### 22.3 Declarative UI concept (nhấn mạnh)

- UI là hàm của state: state đổi -> SwiftUI tính lại `body`.
- Không thao tác "set frame từng control" như imperative cũ.
- Tập trung quản lý state đúng chỗ thay vì ép UI cập nhật thủ công.

### 22.4 View modifiers và thứ tự modifier

Thứ tự modifier quyết định kết quả render:

```swift
Text("Hello")
    .padding()
    .background(.yellow)
```

khác với:

```swift
Text("Hello")
    .background(.yellow)
    .padding()
```

Quy tắc nhớ nhanh:

- Modifier layout (padding/frame) ảnh hưởng kích thước vùng trước/sau.
- Modifier style (foreground/background/clip) áp lên vùng hiện tại.

### 22.5 Asset Catalog và theme cơ bản

- **Asset Catalog** lưu:
  - ảnh (`Image("name")`)
  - màu (`Color("PrimaryColor")`)
  - app icon
- **Dark mode**:
  - Tạo color set theo appearance (Any, Dark).
  - Tránh hard-code màu tuyệt đối cho text/background chính.

### 22.6 Preview data và UI structuring

- **Preview data**: dùng mock model để test nhiều trạng thái (`loading`, `empty`, `error`, `success`).
- **UI structuring**:
  - Tách view lớn thành subview nhỏ.
  - Tách style lặp lại thành modifier/helper.
  - Giữ `body` ngắn, dễ scan.

### 22.7 MVVM overview (bản thực chiến)

- **Model**: dữ liệu domain/DTO/entity.
- **View**: render UI, nhận input người dùng.
- **ViewModel**:
  - xử lý logic trình bày
  - gọi service/repository
  - publish state cho view
- Nguyên tắc: View không chứa business logic nặng.

### 22.8 Programmatic navigation & truyền dữ liệu

- Điều hướng bằng state/path thay vì chỉ dựa vào tap tĩnh.
- Truyền dữ liệu:
  - truyền trực tiếp model nhẹ
  - hoặc truyền `id` rồi fetch trong màn hình đích
- Khuyến nghị:
  - route nên rõ kiểu dữ liệu
  - tránh push lồng quá sâu không kiểm soát.

### 22.9 List UI và tương tác người dùng

- `List`:
  - tối ưu sẵn cho table-style interaction
  - có hỗ trợ swipe actions, delete/move.
- `LazyVStack`:
  - linh hoạt layout hơn trong `ScrollView`
  - tự làm thêm nhiều hành vi (separator, swipe custom).
- **Identifiable**:
  - id ổn định giúp diff/re-render đúng.
  - tránh dùng index làm id cho dữ liệu thay đổi thứ tự.
- **Empty state UI**:
  - luôn có màn hình rỗng rõ ràng để tránh cảm giác app lỗi.

### 22.10 Service layer concept (networking)

- Service/Repository là lớp trung gian giữa UI và API.
- Trách nhiệm:
  - tạo request
  - parse response
  - map lỗi domain
- Lợi ích:
  - ViewModel gọn
  - test dễ bằng mock service
  - thay backend/API không ảnh hưởng UI nhiều.

### 22.11 App lifecycle trong SwiftUI

#### `@main App`

- Entry point của ứng dụng.

#### `ScenePhase`

- `active`: app đang tương tác.
- `inactive`: chuyển trạng thái tạm.
- `background`: app xuống nền.

```swift
@Environment(\.scenePhase) private var scenePhase

.onChange(of: scenePhase) { _, phase in
    switch phase {
    case .active:
        break
    case .inactive:
        break
    case .background:
        break
    @unknown default:
        break
    }
}
```

Ứng dụng thực tế:

- lưu tạm state khi vào background
- refresh dữ liệu nhẹ khi active lại
- dừng task không cần thiết để tiết kiệm pin.

### 22.12 Loading / Error / Success state pattern

Nên chuẩn hóa UI state thay vì dùng nhiều bool rời rạc.

```swift
enum ViewState<T> {
    case idle
    case loading
    case success(T)
    case error(String)
}
```

Ưu điểm:

- code dễ đọc
- tránh trạng thái mâu thuẫn (`isLoading == true` nhưng vẫn có error cũ)
- `switch` exhaustiveness giúp không quên case UI.
