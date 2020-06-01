### Buffers
Class Buffer
* capacity() - size
* limit() - available size
* position() - current position
* remaining() - rest, equals to limit - position.

Relative read: get(), get(T[]), get(T[], offset, length)
Absolute read: get(int)

Relative write: put(T), put(T[]), put(T[], offset, length)
Absolute write: put(index, byte)
Throws ReadOnlyBufferException

clear() - prepares buffer for writing (position = 0, limit = capacity)

flip() - prepares buffer for reading (position = 0, limit = old position)