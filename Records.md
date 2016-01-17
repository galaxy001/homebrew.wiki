It seems git cannot show pulled details directly, thus indexed here.

# truncate

[truncate 0.9: truncate a file to a given size #47883](https://github.com/Homebrew/homebrew/pull/47883)

[4 commits](https://github.com/Homebrew/homebrew/pull/47883/commits)

https://github.com/galaxy001/homebrew/commit/b7b4a974dbf6042865e52d85dbd0acc0374d4c9c

Tips:

* 可以用`version "0.9"`来强制指定版本号
* 可以用`patch :DATA`及文件尾部如下附加段来附带单个小patch。
````diff
__END__
end
diff -Naur truncate-0.8/truncate.c truncate/truncate.c
--- truncate-0.8/truncate.c	2009-04-03 14:39:56 +0800
+++ truncate/truncate.c	2016-01-09 12:26:28 +0800
@@ -9,7 +9,15 @@
 #include <sys/stat.h>
 #include <fcntl.h>

-#include "error.h"
+//#include "error.h"
+void error_exit(char *format, ...);
+
+#ifdef __APPLE__
+#define off64_t off_t
+#define stat64 stat
+#define ftruncate64 ftruncate
+#define fstat64 fstat
+#endif

 off64_t get_file_size(char *file_name)
 {
````
---
