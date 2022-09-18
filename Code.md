## Code

There are 2 core code in this package.

Inspired by [tinkertanker/DroidKit](https://github.com/tinkertanker/DroidKit) and are also built on a **'Concurrency'** basis with [AsyncBluetooth](https://github.com/manolofdez/AsyncBluetooth).

### - DroidConnector.swift

```.swift
public protocol DroidConnectorProtocol: AnyObject {
    var eventPublisher: AnyPublisher<CentralManagerEvent, Never> { get }
    
    /// CentralManager Method
    func scan() async throws
    func connect() async throws
    func disconnect() async throws
    
    /// Peripheral Method
    func discoverServices() async throws
    func discoverCharacteristics() async throws
    func setNotifyValue(with characteristic: Characteristic) async throws
    func setNotifyValues() async throws
    func writeValue(command: UInt8, payload: [UInt8]) async throws
}
```

This code contains the implementation around **Bluetooth**. You can access it, but basically you don't have to do it.

### - DroidOperator.swift

```.swift
public protocol DroidOperatorProtocol: AnyObject {
    var eventPublisher: AnyPublisher<CentralManagerEvent, Never> { get }
    
    /// Connection Method
    func connect() async throws
    func disconnect() async throws
    
    /// Action Method
    func action(command: DroidCommand, payload: [UInt8]) async throws
    func go(at speed: Double) async throws
    func back(at speed: Double) async throws
    func turn(by degree: Double) async throws
    func stop(_ type: DroidWheel) async throws
    func changeLEDColor(to color: UIColor) async throws
    func playSound(_ type: DroidSound) async throws
    func wait(for seconds: Double) async throws
}
```

This code contains the implementation around droid operation. You can operate droid.

