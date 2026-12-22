# macOS future port

There is currently no usable Mac, so do not claim that macOS flashing works. Platform detection returns `PLATFORM_NOT_VALIDATED`: it does not load the Windows Provider, install drivers or send USB commands.

Shared parts: Agent to-do/task IDs, diagnostics, patch matching, the camera-side worker and full readback rules.

Host interfaces that still need implementation:

- Device enumeration, stable body identity, and normal/service identity matching.
- Taking over and releasing the libusb/system USB interface; investigate busy devices, authorization and re-enumeration instead of assuming sudo is enough for all device contention.
- Python, libusb, compression and build components for the target architecture, plus asset and license manifests.
- A native trusted entry point, protected execution directory, authorization and independent background process; the Windows EXE, SID, Scheduled Tasks, WinUSB or msvcrt cannot be reused.
- macOS directories, locks, cleanup after disconnection, and storage-connection recovery.

Acceptance order: platform component starts → no-device check → real M4 enumeration → normal/service switch and exit → complete read-only p1 and recovery → single patch and independent readback → menu handoff and actual installation. Only open OS versions/architectures that pass acceptance; record Intel and Apple Silicon separately.

libusb backend reference: https://github.com/libusb/libusb/blob/master/libusb/os/darwin_usb.c . Borrowing interface implementations does not equal a verified M4 update chain.
