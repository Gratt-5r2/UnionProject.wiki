# class `Thread`
`Thread()` - creates empty thread context.\
`Thread( HPROC function )` - creates thread context to function.\
`void Init( HPROC function )` - sets function of this thread.\
`ulong Detach( void* argument = Null )` - starts this thread and send argument.\
`ulong DetachSuspended( void* argument = Null )` - starts this thread suspended and send argument.\
`void Break()` - unsafe stop this thread.\
`void Suspend()` - pause this thread.\
`void Resume()` - continue this thread.\
`void SetPriority( int priority )` - set this thread priority.\
`int GetPriority()` - returns this thread priority.\
`int WaitForEnd( const int& milliseconds = INFINITE ) const` - wait to end of thread execution (or time)\
`HPROC GetFunction()` - returns pointer to thread function.\
`ulong GetID()` - returns system ID of this thread.\
`HANDLE GetHandle()` - returns system handle of this thread.\
`static int WaitForEnd( const Array<Thread> threads, const int& milliseconds = INFINITE )` - wait for all threads end (or time).

# Thread priorities
`THREAD_TO_BACKGROUND`\
`THREAD_FROM_BACKGROUND`\
`THREAD_IDLE`\
`THREAD_LOW`\
`THREAD_NORMAL_LOW`\
`THREAD_NORMAL`\
`THREAD_NORMAL_HIGH`\
`THREAD_HIGH`\
`THREAD_CRITICAL`

# Example
```cpp
void foo(int i) {
  for( ; i < 30; i++ )
    Sleep( 1000 );
}

void Test() {
  Array<Thread> threads;
  for( int i = 0; i < 20; i++ )
    threads.Create( &foo ).Detach( (void*&)i );

  Thread::WaitForEnd( threads );
  cmd << "All threads completed\n";
}
```