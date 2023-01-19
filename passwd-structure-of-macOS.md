https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpwuid.3.html

```
struct passwd {
    char    *pw_name;       /* user name */
    char    *pw_passwd;     /* encrypted password */
    uid_t   pw_uid;         /* user uid */
    gid_t   pw_gid;         /* user gid */
    time_t  pw_change;      /* password change time */
    char    *pw_class;      /* user access class */
    char    *pw_gecos;      /* Honeywell login info */
    char    *pw_dir;        /* home directory */
    char    *pw_shell;      /* default shell */
    time_t  pw_expire;      /* account expiration */
    int     pw_fields;      /* internal: fields filled in */
};
```

### How to get `Passwd` by `getpwuid_r` with JNA

```
$ ls
JnaSample.java  jna-5.12.1.jar
$ javac -cp jna-5.12.1.jar JnaSample.java
$ java -cp .:jna-5.12.1.jar JnaSample
```

```
// JnaSample.java
import com.sun.jna.Library;
import com.sun.jna.Native;
import com.sun.jna.Structure;

import java.util.List;
import java.util.Arrays;

interface C extends Library {
  C INSTANCE = Native.load("c", C.class);

  int geteuid();
  int getpwuid_r(int uid, Passwd pwd, byte[] buf, int buflen, Passwd ppwd);

  class Passwd extends Structure {
    public String pw_name;
    public String pw_passwd;
    public int pw_uid;
    public int pw_gid;
    public long pw_change;
    public String pw_class;
    public String pw_gecos;
    public String pw_dir;
    public String pw_shell;
    public long pw_expire;
    public int pw_fields;

    @Override
    protected List<String> getFieldOrder() {
      return Arrays.asList(
        "pw_name", "pw_passwd", "pw_uid", "pw_gid", "pw_change", "pw_class",
        "pw_gecos", "pw_dir", "pw_shell", "pw_expire", "pw_fields");
    }
  }
}

public class JnaSample {
  public static void main(String[] args) {
    int uid = C.INSTANCE.geteuid();
    System.out.println("uid = " + uid);

    var buf = new byte[65536];
    var pwd = new C.Passwd();
    var ppwd = new C.Passwd();
    int ret = C.INSTANCE.getpwuid_r(uid, pwd, buf, buf.length, ppwd);
    System.out.println("pwd = " + pwd);
  }
}
```