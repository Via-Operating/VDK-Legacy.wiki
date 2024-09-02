# Internals 101

How VDK Works is similar to Windows. Let me explain:

There is essentially 2 modes for the OS to work in:
- Native
- v32

Native is bare bones kernel mode. The mode that the kernel panic is in, essentially.

v32 is where all apps operate in, it's more restricted than kernel mode. Your desktop, apps, everything you use is in v32 mode. It uses the v32 API and syscalls.

You can use Native mode for something like a GUI-Free mode, although it's very hard to get in without modifying source. In layman's terms:

- Native: MS-DOS
- v32: Normal OS