# class `Semaphore`
Allows to limit count of parallel threads.

`Semaphore( const int& size )` - maximum count of threads\
`bool_t Enter()` - thread starts.\
`bool_t Leave()` - thread ends.


# Example
```cpp
Semaphore smf( 4 );

void foo( int thread_id ) {
  smf.Enter();
  Sleep( 2000 );
  cmd << thread_id << endl;
  smf.Leave();
}

void Test() {
  for( int i = 0; i < 20; i++ )
    Thread( &foo ).Detach( (void*&)i );
}
```