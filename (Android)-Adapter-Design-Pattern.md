## `About adapter pattern`
* We can consider an adapter pattern like the adapter of a computer for reading many types of cards.
* We use a single adapter for all types.

## Example
* Consider there is a new device we want to connect to our `computer` via `Bluetooth`
* `Computer` has a `Bluetooth` device which connects to external devices via `Bluetooth
* The software of the new device that has to be connected to the computer is different.
* Similarly the software of the computer Bluetooth is different.
* Our goal is to make a link between them but both are different and can't be linked directly.
* We use the adapter pattern to solve this problem.

```java
class ThirdPartyBluetoothDevice {
    // ---- > Third party bluetooth device implementation
}
```

```java
class ComputerBluetooth {
    ThirdPartyBluetoothDevice thirdPartyBluetoothDevice
    public void connectDevices()
        connect(bluetoothDevice); // we can't do it
    }
}
```




