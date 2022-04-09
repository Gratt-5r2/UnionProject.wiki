# class `Event`
Allows to set the execution time of threads.

`Event( const int& initalState = True )` - creates event with default state (1 = closed, 0 = opened).\
`bool_t Open()` - set event.\
`bool_t Close()` - reset event.\
`bool_t Wait( const int& milliseconds = INFINITE )` - wait until the event is opened.\
`bool_t IsOpen() const` - checks event opens state.\
`HANDLE GetHandle()` - returns system event handle.

# Example
```cpp
Event evt( 0 );

void thread1() {
  Sleep(10000);
  evt.Close();
}

void thread2() {
  evt.Wait();
  cmd << "first thread end";
}
```