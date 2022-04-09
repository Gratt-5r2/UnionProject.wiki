# class `CConsole`
`static void Show()` - show console window\
`static void Hide()` - hide console window\
`static void Release()` - release console window\
`static void Clear()` - clear console window\
`static HANDLE GetHandle()` - returns std handle\
`CCmd& Print( const CStringA& str, const CPID& cp = ANSI_CODEPAGE_CYRILLIC )` - print ANSI text\
`CCmd& Print( const CStringW& str )` - print UNICODE text\
`CCmd& Print( const text str, const CPID& cp = ANSI_CODEPAGE_CYRILLIC )` - print `char*` text\
`CCmd& Print( const wtext str )` - print `wchar_t*` text\
`CCmd& operator << ( any ptr )` - print object\