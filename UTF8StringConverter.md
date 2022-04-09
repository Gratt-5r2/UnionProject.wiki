# class `UTF8StringConverter`
`void ToUTF8( CStringA src, const uint32& srcCodePage = ANSI_CODEPAGE_DEFAULT )` - convert ANSI string by codepage to UTF8 ptr.\
`void ToUTF8( CStringW src )` - convert UNICODE string to UTF8 ptr.\
`void ToUnicode( CStringW& dst )` - convert UTF8 ptr to UNICODE string.\
`void ToAnsi( CStringA& dst, const uint32& srcCodePage = ANSI_CODEPAGE_DEFAULT )` - convert UTF8 ptr to ANSI string with codepage.\
`bool_t WriteToFile( CStringA fileName, const ELineBreak& lb = LB_CRLF )` - write UTF8 file with custom EOL\
`bool_t WriteToFile( CStringW fileName, const ELineBreak& lb = LB_CRLF )` - write UTF8 file with custom EOL\
`bool_t ReadFromFile( CStringA fileName )` - read text file\
`bool_t ReadFromFile( CStringW fileName, const uint32& srcCodePage = ANSI_CODEPAGE_DEFAULT )` - read text file with codepage\
`bool_t ReadFromVdf( CStringA fileName, const long& flags )` - read text file from VDFS\
`bool_t ReadFromVdf( CStringW fileName, const long& flags, const uint32& srcCodePage = ANSI_CODEPAGE_DEFAULT )` - read text file from VDFS with codepage\