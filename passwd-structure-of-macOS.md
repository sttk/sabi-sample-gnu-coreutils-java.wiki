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

### How to get `Passwd` by `getpwuid_r` with JNI

```
$ ls
JniSample.c  JniSample.java
$ javac -h . JniSample.java
$ gcc -fPIC -I "$JAVA_HOME/include" -I "$JAVA_HOME/include/darwin" -dynamiclib -o libsample.dylib -shared JniSample.c
$ java -Djava.library.path=. JniSample
```

```
// JniSample.java
class Passwd {                                                                  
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
}

class Err {
  public int eno;
}

public class JniSample {

  public native int getEuid();
  public native void getPwdByUid(int uid, Passwd pwd, Err err);

  static {
    System.loadLibrary("sample");
  }

  public static void main(String[] args) {
    var sample = new JniSample();

    var uid = sample.getEuid();
    System.out.println("uid = " + uid);

    var pwd = new Passwd();
    var err = new Err();
    sample.getPwdByUid(uid, pwd, err);
    System.out.println("pwd.pw_name = " + pwd.pw_name);
    System.out.println("pwd.pw_passwd = " + pwd.pw_passwd);
    System.out.println("pwd.pw_uid = " + pwd.pw_uid);
    System.out.println("pwd.pw_gid = " + pwd.pw_gid);
    System.out.println("pwd.pw_change = " + pwd.pw_change);
    System.out.println("pwd.pw_gecos = " + pwd.pw_gecos);
    System.out.println("pwd.pw_dir = " + pwd.pw_dir);
    System.out.println("pwd.pw_shell = " + pwd.pw_shell);
    System.out.println("pwd.pw_expire = " + pwd.pw_expire);
    System.out.println("pwd.pw_fields = " + pwd.pw_fields);
    System.out.println("err.eno = " + err.eno);
  }
}
```

```
// JniSample.c
#include <jni.h>
#include <unistd.h>                                                             
#include <stdlib.h>
#include <sys/types.h>
#include <sys/errno.h>
#include <pwd.h>
#include "JniSample.h"

void setIntField
  (JNIEnv *env, jobject jpwd, jclass jpwdCls, const char* name, int v)
{
  jfieldID jfid;
  jfid = (*env)->GetFieldID(env, jpwdCls, name, "I");
  (*env)->SetIntField(env, jpwd, jfid, v);
}

void setLongField
  (JNIEnv *env, jobject jpwd, jclass jpwdCls, const char* name, long v)
{
  jfieldID jfid;
  jfid = (*env)->GetFieldID(env, jpwdCls, name, "J");
  (*env)->SetIntField(env, jpwd, jfid, v);
}

void setStringField
  (JNIEnv *env, jobject jpwd, jclass jpwdCls, const char* name, char *v)
{
  jstring jstr;
  jfieldID jfid;
  jstr = (*env)->NewStringUTF(env, v);
  jfid = (*env)->GetFieldID(env, jpwdCls, name, "Ljava/lang/String;");
  (*env)->SetObjectField(env, jpwd, jfid, jstr);
  (*env)->DeleteLocalRef(env, jstr);
}

JNIEXPORT jint JNICALL Java_JniSample_getEuid
  (JNIEnv *env, jobject me)
{
  return (jint) geteuid();
}

JNIEXPORT void JNICALL Java_JniSample_getPwdByUid
  (JNIEnv *env, jobject me, jint juid, jobject jpwd, jobject jerr)
{
  struct passwd pwd;
  struct passwd *ppwd;
  char *buf;
  size_t bufsize;
  jclass jpwdCls, jerrCls;
  jfieldID jfid;
  jstring jstr;
  int ret;

  jpwdCls = (*env)->GetObjectClass(env, jpwd);
  jerrCls = (*env)->GetObjectClass(env, jerr);

  bufsize = sysconf(_SC_GETPW_R_SIZE_MAX);
  if (bufsize == -1) {
    bufsize = 16384;
  }
  buf = malloc(bufsize);
  if (buf == NULL) {
    jfid = (*env)->GetFieldID(env, jerrCls, "eno", "I");
    (*env)->SetIntField(env, jerr, jfid, ENOMEM);
    goto END;
  }

  ret = getpwuid_r((int) juid, &pwd, buf, bufsize, &ppwd);
  if (ret != 0) {
    jfid = (*env)->GetFieldID(env, jerrCls, "eno", "I");
    (*env)->SetIntField(env, jerr, jfid, ret);
    goto END;
  }

  setStringField(env, jpwd, jpwdCls, "pw_name", pwd.pw_name);
  setStringField(env, jpwd, jpwdCls, "pw_passwd", pwd.pw_passwd);
  setIntField(env, jpwd, jpwdCls, "pw_uid", pwd.pw_uid);
  setIntField(env, jpwd, jpwdCls, "pw_gid", pwd.pw_gid);
  setLongField(env, jpwd, jpwdCls, "pw_change", pwd.pw_change);
  setStringField(env, jpwd, jpwdCls, "pw_class", pwd.pw_class);
  setStringField(env, jpwd, jpwdCls, "pw_gecos", pwd.pw_gecos);
  setStringField(env, jpwd, jpwdCls, "pw_dir", pwd.pw_dir);
  setStringField(env, jpwd, jpwdCls, "pw_shell", pwd.pw_shell);
  setLongField(env, jpwd, jpwdCls, "pw_expire", pwd.pw_expire);
  //setIntField(env, jpwd, jpwdCls, "pw_fields", pwd.pw_fields); //-> cause error: no member named 'pw_fields' in 'struct passwd'

END:
  (*env)->DeleteLocalRef(env, jpwdCls);
  (*env)->DeleteLocalRef(env, jerrCls);
  free(buf);
}
```