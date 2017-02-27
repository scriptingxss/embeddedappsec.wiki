##
#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-17T16:39:18&#39;
NOTE: &#39;Showing an embedded stack is of interest, but more important would be to define what type of threat is proposed to be covered by the requirement spec.&#39;
NOTE: &#39;I see propositions for stack overflow and signature but nothing on firewall or file system protection which should come with a higher priority than stackoverflow for most devices.&#39;
NOTE: &#39;In Automotive Grade Linux (AGL) we have a similar issue. IF you waqnt to see how we are trying to address it you can get a look at our documentation. Needs for Embedded devices should not be far off.&#39;
NOTE: &#39;http://docs.automotivelinux.org/docs/architecture/en/dev/reference/security/05-security-concepts.html&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-13T03:15:21&#39;
NOTE: &#39;We can come up with an intro section.. Would you like to start it off? I think that is a great idea to have an image of an embedded stack. Something like &quot;http://www.slideshare.net/cisoplatform7/embedded-systems-security-building-a-more-secure-device&quot; slide 7? Feel free to suggest or create an example image of an embedded stack.&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-13T02:58:14&#39;
NOTE: &#39;I will add this text. I think it would be good to add introduction section, and add illustration of the space we talking about. For example, here is Embedded stack, here are the security mechanisms, here are the pitfalls. In a sense to give and overview of the verticals.&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-13T02:48:27&#39;
NOTE: &#39;Added a table of contents.. Can you elaborate on secure embedded OS? (free).. Linking is definitely a good item to add..&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-18T04:25:47&#39;
NOTE: &#39;It is a great start and I am very exited to see this document go out to developers. There is several things missing: Secure Embedded OS, infor mation about linking (don&#39;t link what you don&#39;t need). Could we add table of content and fill to get a better overview?&#39;]

#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-18T04:25:47&#39;
NOTE: &#39;Sorry to come once again on AGL, but it&#39;s an easy example that I know well. We are treating Middleware and Application as not part of the OS and we run them in isolation. I beleive that it&#39;s a solution that make sense at a generic level and running middlewre a an application with different name space, Cgroup and MAC, reduce greatly the need to know everything before the start.&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-18T01:39:22&#39;
NOTE: &#39;Exactly, if we add IoT stack across all tiers of application, define stacks on each tier, and co-relate different mechanisms to a stack and tier, that would make sense?&#39;]
Embedded AppSec Best Practices (v1 Draft)

( [Wiki Page](https://www.owasp.org/index.php/OWASP_Embedded_Application_Security))



**Executive Summary**

Every year the prevalent use of embedded software within enterprise and consumer devices continues to rise exponentially. With widespread publicity of the Internet of Things, more and more devices are becoming network connected evidencing how essential it is to create secure coding guidelines for embedded software. Embedded Application Security is often not a high priority for embedded developers when they are producing devices such as Routers, Managed Switches, Medical Devices, Industrial Control Systems (ICS), VoIP phones, IoT devices, and ATM Kiosks due to other challenges outside of development. Other challenges developers face may include, but are not limited to, the Original Design Manufacturer (ODM) supply chain, limited memory, a small stack, and the challenge of pushing firmware updates securely to an endpoint. The goal of this project is to create a list of best practices, provide practical guidance to embedded developers, and to draw on the resources that OWASP already has to bring application security expertise to the embedded world. It is important to note, each of the items and guidance points listed below are longstanding within software security. This document purely tailors issues that OWASP has previously provided guidance upon (e.g. [OWASP Top 10](https://www.owasp.org/index.php/Category:OWASP_Top_Ten_Project), [Mobile Top 10](https://www.owasp.org/index.php/Projects/OWASP_Mobile_Security_Project_-_Top_Ten_Mobile_Risks), etc..) to the embedded community.
_#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-27T23:51:59&#39;
NOTE: &#39;You are correct however, there is proof that each of the items listed (Routers, Managed Switches, Medical Devices, Industrial Control Systems (ICS), VoIP phones, IoT devices, and ATM Kiosks) have been found to be running linux embedded operating systems. Nevertheless I believe its a great area to start since embedded linux is free and not a paid solution such as some RTOS environments. I think the disclaimer we have given is sufficient enough for people to understand that the principles remain the same throughout all embedded software (or software in general) but the examples are specific towards embedded linux.&#39;]_
_#
[ANNOTATION:

BY &#39;Carl Shaw&#39;
ON &#39;2017-01-27T23:51:59&#39;
NOTE: &#39;This is a bit of a sweeping statement (and definitely not correct unless an &quot;embedded system&quot; is better defined!).  Linux is increasingly being used in high-end connected embedded systems, but many embedded systems run on CPUs that don&#39;t even run an OS, never mind even a simple RTOS!  The memory/CPU/power requirements of Linux often mean that it can&#39;t be used due to cost, battery power consumption, etc.X&#39;
NOTE: &#39;&#39;
NOTE: &#39;Maybe we need to define what we mean as an embedded system for this document or else simply say that we&#39;re using POSIX examples but the principles are the same regardless of the platform or device.&#39;] __Given the prevalence of Linux kernels utilized within embedded devices__ , all code examples are geared towards a POSIX environment but the principles are designed to be platform agnostic._















#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T00:55:13&#39;
NOTE: &#39;&#39;]

#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-21T00:55:13&#39;
NOTE: &#39;&#39;]
Executive Summary

1. Buffer and Stack Overflow Protection

Additional References

2. Injection Prevention

Additional References:

3. Firmware Updates and Cryptographic Signatures

Additional References

4. Usage of Secrets and Keys

Additional References

5.Identity Management

Additional References

6. Embedded Framework and C-Based Toolchain Hardening

Additional References

7. Usage of Debugging Code and Interfaces

Additional References

8. Transport Layer Security

Additional References

9. Usage of Data collection and Storage - Privacy

Additional References

10. Third Party Code and Components

Additional References

Project Leaders

Contributors







**1.**  **Buffer and Stack Overflow Protection**

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-27T23:54:32&#39;
NOTE: &#39;Maybe refrain would be a better word rather than prevent? Feel free to add build rule suggestions in the consideration section below.&#39;]

#
[ANNOTATION:

BY &#39;Anonymous&#39;
ON &#39;2017-01-27T23:54:32&#39;
NOTE: &#39;nothing in this section actually \_prevents\_ the use of these unsafe functions. As one possible example, consider adding the following to the build rules to cause a build failure in the event that such bad code is added: &quot;-Dstrcat=strcat\_use\_strncat\_instead&quot;&#39;]
Prevent the use of known dangerous functions and APIs in efforts to protect against memory-corruption vulnerabilities within firmware. (e.g. Use of [unsafe C functions](https://www.securecoding.cert.org/confluence/display/c/VOID+MSC34-C.+Do+not+use+deprecated+and+obsolete+functions) - [strcat, strcpy, sprintf, scanf](http://cwe.mitre.org/data/definitions/676.html#Demonstrative%20Examples)) Memory-corruption vulnerabilities such as buffer overflows can consist of overflowing the stack ( [Stack overflow](https://en.wikipedia.org/wiki/Stack_buffer_overflow)) or overflowing the heap ( [Heap overflow](https://en.wikipedia.org/wiki/Heap_overflow)).  For simplicity purposes, this document does not distinguish between these two types. In the event a buffer overflow has been detected and exploited by an attacker, the instruction pointer  register is overwritten to execute the arbitrary malicious code provided by the attacker.



**Finding Vulnerable C functions in source code. Example: Utilize the &quot;find&quot; command below within a &quot;C&quot; repository to find vulnerable C functions such as &quot;strncpy&quot; and &quot;strlen&quot; in source code.  **

find . -type f -name &#39;\*.c&#39; -print0|xargs -0 grep -e &#39;strncpy.\*strlen&#39;|wc -l

Usage of deprecated functions, [**Noncompliant Code Example**](https://www.securecoding.cert.org/confluence/display/c/VOID+STR35-C.+Do+not+copy+data+from+an+unbounded+source+to+a+fixed-length+array):This noncompliant code example assumes that gets() will not read more than BUFSIZ - 1 characters from stdin. This is an invalid assumption, and the resulting operation can cause a buffer overflow. Note further that BUFSIZ is a macro integer constant, defined in stdio.h, representing a suggested argument to setvbuf() and not the maximum size of such an input buffer.

The gets() function reads characters from the stdin into a destination array until end-of-file is encountered or a newline character is read. Any newline character is discarded, and a null character is written immediately after the last character read into the array.

#include &lt;stdio.h&gt;

void func(void) {

  char buf[BUFSIZ];

  if (gets(buf) == NULL) {

    /\* Handle error \*/

  }

}

**Compliant Example** : The fgets() function reads, at most, one less than a specified number of characters from a stream into an array. This solution is compliant because the number of bytes copied from stdin to buf cannot exceed the allocated memory:

#include &lt;stdio.h&gt;

#include &lt;string.h&gt;

enum { BUFFERSIZE = 32 };

void func(void) {

  char buf[BUFFERSIZE];

  int ch;

  if (fgets(buf, sizeof(buf), stdin)) {

    /\* fgets succeeds; scan for newline character \*/

    char \*p = strchr(buf, &#39;\n&#39;);

    if (p) {

      \*p = &#39;\0&#39;;

    } else {

      /\* Newline not found; flush stdin to end of line \*/

      while (((ch = getchar()) != &#39;\n&#39;)

            &amp;&amp; !feof(stdin)

            &amp;&amp; !ferror(stdin))

        ;

    }

  } else {

    /\* fgets failed; handle error \*/

  }

}

**#
[ANNOTATION:

BY &#39;Carl Shaw&#39;
ON &#39;2017-01-26T06:04:18&#39;
NOTE: &#39;Would this not be better in the &quot;Securing Sensitive Information&quot; section as it is how to prevent information leakage?X&#39;] ****Storing Sensitive Data, Noncompliant** [Example](https://www.securecoding.cert.org/confluence/display/c/MEM03-C.+Clear+sensitive+information+stored+in+reusable+resources): In this example, sensitive information stored in the dynamically allocated memory referenced by secret is copied to the dynamically allocated buffer, new\_secret, which is processed and eventually deallocated by a call to free(). Because the memory is not cleared, it may be reallocated to another section of the program where the information stored in new\_secret may be unintentionally leaked.

| char \*secret; /\* Initialize secret \*/ char \*new\_secret;size\_t size = strlen(secret);

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T00:43:02&#39;
NOTE: &#39;design dev process would make sense to put in the document. Have a look at my defcon presentation for these details that we can put in the next version - https://docs.google.com/presentation/d/1fMh9n1O\_5Da54MfZgTvFJigMh34BR4gD08GFEQZd7mY&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-18T01:40:27&#39;
NOTE: &#39;It seems would be feasible to add a section about the design/development process not only about the code pitfalls?&#39;]

#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-17T16:39:10&#39;
NOTE: &#39;Best practice to avoid these type off error is to integrate a static analysis phase and enforce the right compiler option in the Continuous Integration process.&#39;
NOTE: &#39;In my experience that is the only practical solution. This is done in tizen, it&#39;s a pain at start but it works.&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-10T12:32:49&#39;
NOTE: &#39;This example demonstrates that the &quot;secret&quot; variable which then copied over to &quot;new\_secret&quot;  does not sanitize (\ 0) its buffer before freeing the new\_secret. To your point, SIZE\_MAX variable is a macro (in stdint.h) which is set to a minimum of 65535 by default. SIZE\_MAX is the largest possible value that a size\_t could take, so it is not possible to have anything larger than SIZE\_MAX. This should help you here https://www.securecoding.cert.org/confluence/display/c/EXP34-C.+Do+not+dereference+null+pointers?focusedCommentId=15630400#comment-15630400&#39;]

#
[ANNOTATION:

BY &#39;Frank Meza&#39;
ON &#39;2017-01-21T00:43:02&#39;
NOTE: &#39;Should this be?&#39;
NOTE: &#39;&#39;
NOTE: &#39;if (size &gt;= SIZE\_MAX) {&#39;
NOTE: &#39;&#39;
NOTE: &#39;  /\* Handle error \*/&#39;
NOTE: &#39;&#39;
NOTE: &#39;}&#39;]
if (size == SIZE\_MAX) {
  /\* Handle error \*/} new\_secret = (char \*)malloc(size+1);if (!new\_secret) {  /\* Handle error \*/}strcpy(new\_secret, secret); /\* Process new\_secret... \*/ free(new\_secret);new\_secret = NULL; |
| --- |

**Storing Sensitive Data, Compliant Example** : To prevent information leakage, dynamic memory containing sensitive information should be sanitized before being freed. Sanitization is commonly accomplished by clearing the allocated space (that is, filling the space with &#39;\0&#39; characters).

char \*secret;

/\* Initialize secret \*/

char \*new\_secret;

size\_t size = strlen(secret);

if (size == SIZE\_MAX) {

  /\* Handle error \*/

}

/\* Use calloc() to zero-out allocated space \*/

new\_secret = (char \*)calloc(size+1, sizeof(char));

if (!new\_secret) {

  /\* Handle error \*/

}

strcpy(new\_secret, secret);

/\* Process new\_secret... \*/

/\* Sanitize memory  \*/

memset\_s(new\_secret, &#39;\0&#39;, size);

free(new\_secret);

new\_secret = NULL;



strncat() is a variation on the original strcat() library function.  Both are used to append one NULL terminated C string to another.  The danger with the original strcat() was that the caller might provide more data than can fit into the receiving buffer, thereby overrunning it.  The most common result of this is a segmentation violation.  A worse result is the silent and undetected corruption of whatever followed the receiving buffer in memory.

strncat() adds an additional parameter allowing the user to specify the maximum number of bytes to copy.  This is NOT the amount of data to copy.  It is NOT the size of the source data.  It is a limit to the amount of data to copy and is usually set to the size of the receiving buffer.

**Compliant Example**  **usage of &quot;strncat&quot;**** :**

char buffer[SOME\_SIZE];

strncat( buffer, SOME\_DATA, sizeof(buffer)-1);

**NonCompliant Example usage of &quot;strncat**&quot; **:**

strncat( buffer, SOME\_DATA, strlen( SOME\_DATA ));

The screenshot below demonstrates stack protection support being enabled while building a firmware image utilizing buildroot.


**Considerations:**

- What kind of buffer and where it resides: physical, logical, virtual memory
-
●●
#
[ANNOTATION:

BY &#39;Anonymous&#39;
ON &#39;2017-01-23T21:13:52&#39;
NOTE: &#39;these would seem to fit better in section 4 (regarding secure handling of secrets) as they are not really overflow related.&#39;]
What data will remain when the buffer is freed or left around to LRU out
- What strategy will be followed to insure old buffer do not leak data (example: clear buffer after use)
- Initialize buffers to known value on allocation
- Consider where variables are stored: stack, static or allocated structure
-
●●
#
[ANNOTATION:

BY &#39;Anonymous&#39;
ON &#39;2017-01-23T21:16:22&#39;
NOTE: &#39;same comment as above (move to section 4), but note that many compilers will optimize out such protective code, so each compiler needs explicit testing for this. more here: http://www.daemonology.net/blog/2014-09-06-zeroing-buffers-is-insufficient.html&#39;]
Dispose and securely wipe sensitive information stored in buffers or temporary files during runtime after they are no longer needed (e.g. Wipe buffers from locations where personally identifiable information(PII) is stored before releasing the buffers)
- Explicitly initialize variables
- Ensure secure compiler flags or switches are utilized upon each firmware build. (e.g. For GCC -fPIE, -fstack-protector-all, -Wl,-z,noexecstack, -Wl,-z,noexecheap etc.. See additional references section for more details.)
- Use safe equivalent functions for known vulnerable functions such as (non-exhaustive list below):
  - gets() -&gt; fgets()
  - strcpy() -&gt; strncpy()
  - strcat() -&gt; strncat()
  - sprintf() -&gt; snprintf()
- Those functions that do not have safe equivalents should be rewritten with safe checks implemented

Additional References

- OSS (Open Source Software) Static Analysis Tools
  - Use of [flawfinder](http://www.dwheeler.com/flawfinder/) and [PMD](https://pmd.github.io/) for C
  - Use of [cppcheck](http://cppcheck.sourceforge.net/) for [C++](https://github.com/struct/mms/blob/master/Modern_Memory_Safety_In_C_CPP.pdf)
- [http://www.dwheeler.com/secure-programs/Secure-Programs-HOWTO/library-c.html](http://www.dwheeler.com/secure-programs/Secure-Programs-HOWTO/library-c.html)
- [https://www.owasp.org/index.php/C-Based\_Toolchain\_Hardening#GCC.2FBinutils](https://www.owasp.org/index.php/C-Based_Toolchain_Hardening#GCC.2FBinutils)
- [https://www.owasp.org/index.php/Buffer\_overflow\_attack](https://www.owasp.org/index.php/Buffer_overflow_attack)
- [https://www.owasp.org/images/2/2e/OWASP\_Code\_Review\_Guide-V1\_1.pdf](https://www.owasp.org/images/2/2e/OWASP_Code_Review_Guide-V1_1.pdf) (Page 113-114)
- [University of Pittsburgh - Secure Coding C/C++: String Vulnerabilities (PDF)](http://www.sis.pitt.edu/jjoshi/courses/IS2620/Spring07/Lecture3.pdf)



2. Injection Prevention

Ensure all untrusted data and user input is validated, sanitized, and/or output encoded to prevent from unintended system execution. There are various injection attacks within application security such as operating system (OS) command injection, JavaScript injection (XSS), SQL injection, and others such as XPath injection. However, the most prevalent of the injection attacks within embedded software pertain to OS command injection; when an application accepts untrusted/insecure input and passes it to external applications (either as the application name itself or arguments) without validation or proper escaping.

[**Noncompliant Code Example**](https://www.securecoding.cert.org/confluence/pages/viewpage.action?pageId=2130132) of using operating system calls:

In this noncompliant code example, the system() function is used to execute any\_cmd in the host environment. Invocation of a command processor is not required.

#include &lt;string.h&gt;

#include &lt;stdlib.h&gt;

#include &lt;stdio.h&gt;

enum { BUFFERSIZE = 512 };

void func(const char \*input) {

  char cmdbuf[BUFFERSIZE];

  int len\_wanted = snprintf(cmdbuf, BUFFERSIZE,

                            &quot;any\_cmd &#39;%s&#39;&quot;, input);

  if (len\_wanted &gt;= BUFFERSIZE) {

    /\* Handle error \*/

  } else if (len\_wanted &lt; 0) {

    /\* Handle error \*/

  } else if ( **system** (cmdbuf) == -1) {

    /\* Handle error \*/

  }

}

If this code is compiled and run with elevated privileges on a Linux system, an attacker can create an account by entering the following string: any\_cmd &#39;happy&#39;; useradd &#39;attacker&#39;  which would be interpreted as:

any\_cmd &#39;happy&#39;;

useradd &#39;attacker&#39;

**Compliant Example** :In this compliant solution, the call to system() is replaced with a call to execve(). The exec family of functions does not use a full shell interpreter, so it is not vulnerable to command-injection attacks, such as the one illustrated in the noncompliant code example.

The execlp(), execvp(), and (nonstandard) execvP() functions duplicate the actions of the shell in searching for an executable file if the specified filename does not contain a forward slash character (/). As a result, they should be used without a forward slash character (/) only if the PATH environment variable is set to a safe value.

The execl(), execle(), execv(), and execve() functions do not perform path name substitution.

Additionally, precautions should be taken to ensure the external executable cannot be modified by an untrusted user, for example, by ensuring the executable is not writable by the user. This compliant solution is significantly different from the preceding noncompliant code example. First, input is incorporated into the args array and passed as an argument to execve(), eliminating concerns about buffer overflow or string truncation while forming the command string. Second, this compliant solution forks a new process before executing &quot;/usr/bin/any\_cmd&quot; in the child process. Although this method is more complicated than calling system(), the added security is worth the additional effort.

#include &lt;sys/types.h&gt;

#include &lt;sys/wait.h&gt;

#include &lt;unistd.h&gt;

#include &lt;errno.h&gt;

#include &lt;stdlib.h&gt;

void func(char \*input) {

  pid\_t pid;

  int status;

  pid\_t ret;

  char \*const args[3] = {&quot;any\_exe&quot;, input, NULL};

  char \*\*env;

  extern char \*\*environ;

  /\* ... Sanitize arguments ... \*/

  pid = fork();

  if (pid == -1) {

    /\* Handle error \*/

  } else if (pid != 0) {

    while ((ret = waitpid(pid, &amp;status, 0)) == -1) {

      if (errno != EINTR) {

        /\* Handle error \*/

        break;

      }

    }

    if ((ret != -1) &amp;&amp;

      (!WIFEXITED(status) || !WEXITSTATUS(status)) ) {

      /\* Report unexpected child status \*/

    }

  } else {

    /\* ... Initialize env as a sanitized copy of environ ... \*/

    if (execve(&quot;/usr/bin/any\_cmd&quot;, args, env) == -1) {

      /\* Handle error \*/

      \_Exit(127);

    }

  }

}

**Considerations:**

- Do not invoke a command processor via system() or equivalent functions to execute a command.
- If possible, avoid utilizing user data into operation system commands.
- If needed, utilize lookup maps of numbers-to-command-strings for user driven strings that may be passed to the operating system.
- Whitelist accepted commands via a lookup map to ensure only expected parameter values are processed.
- Additional References:

- [Multiple Netgear routers are vulnerable to arbitrary command injection](https://www.kb.cert.org/vuls/id/582384)
- [FTC Charges D-Link Put Consumers&#39; Privacy at Risk Due to the Inadequate Security of Its Computer Routers and Cameras](https://www.ftc.gov/news-events/press-releases/2017/01/ftc-charges-d-link-put-consumers-privacy-risk-due-inadequate)
- [https://www.owasp.org/images/2/2e/OWASP\_Code\_Review\_Guide-V1\_1.pdf](https://www.owasp.org/images/2/2e/OWASP_Code_Review_Guide-V1_1.pdf) (Page 117)
- [https://www.owasp.org/index.php/Command\_Injection](https://www.owasp.org/index.php/Command_Injection)
- [http://cwe.mitre.org/data/definitions/77.html](http://cwe.mitre.org/data/definitions/77.html)
- [http://cwe.mitre.org/data/definitions/78.html](http://cwe.mitre.org/data/definitions/78.html)
- [Bash Command Injection Vulnerability](https://ics-cert.us-cert.gov/advisories/ICSA-14-269-01A)



3.
#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-17T17:02:32&#39;
NOTE: &#39;The biggest challenge is to define how you can upgrade an already compromised system.&#39;
NOTE: &#39;The propose model here only covers the check of the integrity of the kernel but the real question is how that check is done and how the new Flashing is done when the system is already compromised.&#39;
NOTE: &#39;There is no one model fits all, as depending of HW architecture, many solution are provided but as a general rule, the use of a trusted zone or/and secure boot is key but dual partition is also a common solution.&#39;
NOTE: &#39;In AGL we use integrity of the file system and read only mode to reduce that risk, but other model can be selected.&#39;
NOTE: &#39;http://docs.automotivelinux.org/docs/architecture/en/dev/reference/security/05-security-concepts.html#code-integrity-during-execution&#39;]
Firmware Updates and Cryptographic Signatures

Ensure robust update mechanisms utilize cryptographically signed firmware images upon download and when applicable, for updating functions pertaining to third party software. Cryptographic signature allows for verification that files have not been modified or otherwise tampered with since the developer created and signed them. The signing and verification process uses public-key cryptography and it is difficult to forge a digital signature (e.g. PGP signature) without first gaining access to the private key.
#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-20T23:05:35&#39;
NOTE: &#39;It is not as simple as that. True, the developers will have to revoke their (compromised) private key and generate a new pair, but more importantly, there is also a challenge of distributing the new public key to all parties using the software / firmware. What I mean by that is not the sync the key with the PGP keyserver(s), but informing the end-users to revoke the previously used key and download a new public key from a trusted keyserver.&#39;
NOTE: &#39;&#39;
NOTE: &#39;The document, in my opinion, should suggest good key management practices and reference external best practices.&#39;]
In the event a private key is compromised, developers of the software must revoke the compromised key and will need to re-sign all previous firmware releases with the new key.

**Verifying a kernel image signature Example:**

Downloading the kernel images

wget [https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.6.6.tar.xz](https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.6.6.tar.xz)

wget [https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.6.6.tar.sign](https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.6.6.tar.sign)

**Download the public key from a PGP keyserver in order to verify the signature.**

# gpg2 --keyserver hkp://keys.gnupg.net --recv-keys 38DBBDC86092693E

gpg: /root/.gnupg/trustdb.gpg: trustdb created

gpg: key 38DBBDC86092693E: public key &quot;Greg Kroah-Hartman (Linux kernel stable release signing key) &lt;greg@kroah.com&gt;&quot; imported

gpg: no ultimately trusted keys found

gpg: Total number processed: 1

gpg:               imported: 1

**Uncompressing and verifying the .tar firmware image against the signature:**

 # xz -cd linux-4.6.6.tar.xz | gpg2 --verify linux-4.6.6.tar.sign -

gpg: Signature made Wed 10 Aug 2016 06:55:15 AM EDT

gpg:                using RSA key 38DBBDC86092693E

**gpg: Good signature from &quot;Greg Kroah-Hartman (Linux kernel stable release signing key) &lt;greg@kroah.com&gt;&quot; [unknown]**

gpg: WARNING: This key is not certified with a trusted signature!

gpg:          There is no indication that the signature belongs to the owner.

Primary key fingerprint: 647F 2865 4894 E3BD 4571  99BE 38DB BDC8 6092 693E

Notice the WARNING: This key is not certified with a trusted signature! You will now need to verify that the key used to sign the archive really does belong to the owner (in our example, Greg Kroah-Hartman). There are several ways you can do this:

1. Use the Kernel.org web of trust. This will require that you first locate the members of kernel.org in your area and sign their keys. Short of meeting the actual owner of the PGP key in real life, this is your best option to verify the validity of a PGP key signature.
2. Review the list of signatures on the developer&#39;s key by using &quot;gpg --list-sigs&quot;. Email as many people who have signed the key as possible, preferably at different organizations (or at least different domains). Ask them to confirm that they have signed the key in question. You should attach at best marginal trust to the responses you receive in this manner (if you receive any).
3. Use the following site to see trust paths from Linus Torvalds&#39; key to the key used to sign the tarball: pgp.cs.uu.nl. Put Linus&#39;s key into the &quot;from&quot; field and the key you got in the output above into the &quot;to&quot; field. Normally, only Linus or people with Linus&#39;s direct signature will be in charge of releasing kernels.

If you get &quot;BAD signature&quot;

If at any time you see &quot;BAD signature&quot; output from &quot;gpg --verify&quot;, please first check the following first:

1. Make sure that you are verifying the signature against the .tar version of the archive, not the compressed (.tar.xz) version.
2. Make sure the the downloaded file is correct and not truncated or otherwise corrupted.

**Demonstrating #1 above, verifying a signature**  **incorrectly**  **Example** :

# gpg --verify linux-4.6.6.tar.sign linux-4.6.6.tar. **xz**

gpg: Signature made Wed 10 Aug 2016 06:55:15 AM EDT

gpg:                using RSA key 38DBBDC86092693E

**gpg: BAD signature from &quot;Greg Kroah-Hartman (Linux kernel stable release signing key) &lt;greg@kroah.com&gt;&quot; [unknown]**

**Verifying a signature correctly Example** :

# gpg --verify linux-4.6.6.tar.sign linux-4.6.6. **tar**

gpg: Signature made Wed 10 Aug 2016 06:55:15 AM EDT

gpg:                using RSA key 38DBBDC86092693E

**gpg: Good signature from &quot;Greg Kroah-Hartman (Linux kernel stable release signing key) &lt;greg@kroah.com&gt;&quot; [unknown]**

gpg: WARNING: This key is not certified with a trusted signature!

gpg:          There is no indication that the signature belongs to the owner.

Primary key fingerprint: 647F 2865 4894 E3BD 4571  99BE 38DB BDC8 6092 693E



**Considerations:**

- Ensure robust update mechanisms utilize cryptographically signed firmware images for updating functions.
  - GPG (https://github.com/romanz/trezor-agent/blob/master/README-GPG.md)
- Ensure updates are over TLS 1.2 (or higher).
  - Ensure updates validate the public key and certificate chain of the update server
- Include a feature to utilize automatic firmware updates upon a predefined schedule
  - Force updates in highly vulnerable use cases
  - Scheduled push updates should be taken into consideration for certain devices such as medical devices to prevent force updates from creating possible issues.
- Ensure firmware versions are clearly displayed
- Ensure firmware updates include changelogs with security related vulnerabilities included.
- Ensure an anti downgrade protection (anti-rollback) mechanism is employed so that the device cannot be reverted to a vulnerable version

Additional References

- [https://www.kernel.org/signature.html](https://www.kernel.org/signature.html)
- [https://www.owasp.org/index.php/Key\_Management\_Cheat\_Sheet](https://www.owasp.org/index.php/Key_Management_Cheat_Sheet)
- [http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r4.pdf](http://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r4.pdf)
- [https://www.math.utah.edu/~beebe/PGP-notes.html](https://www.math.utah.edu/~beebe/PGP-notes.html)
- [CWE-321: Use of Hard-coded Cryptographic Key - CVE-2013-6952](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2013-6952)
  - [http://www.ioactive.com/pdfs/IOActive\_Belkin-advisory-lite.pdf](http://www.ioactive.com/pdfs/IOActive_Belkin-advisory-lite.pdf)
- [Implementing secure remote firmware updates](https://www.allegrosoft.com/wp-content/uploads/Secure-Firmware-Updates-Paper.pdf)

4.
#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-17T16:42:27&#39;
NOTE: &#39;On simple practical solution is to create a random new root password for each build, it&#39;s so painful that no one will ever keep to default password in deployment. Alternative is to create image with no root password, requiring to add a key after image creation.&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-18T01:56:43&#39;
NOTE: &#39;I think this would be beneficial to elaborate more on several strategies for firmware update.&#39;]

#
[ANNOTATION:

BY &#39;Laurynas Riliskis&#39;
ON &#39;2017-01-18T01:56:43&#39;
NOTE: &#39;we could add min key size as well as MAC size and elaborate on how to deal with the resulted overhead. Especially, in BLE scenarios.&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-14T05:01:36&#39;
NOTE: &#39;Please feel free to add a blurb no min key size when you have a moment.&#39;]

#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-20T23:05:28&#39;
NOTE: &#39;This section as well as the included example do not really deal with keys - that is more or less covered in the previous section (see 3. Firmware Update the Cryptographic Signatures).&#39;]
Securing Sensitive InformationUsage of Secrets and Keys

Do not hardcode secrets such as passwords, usernames, tokens, private keys or similar variants into firmware release images. This also includes the storage of sensitive data that is written to
#
[ANNOTATION:

BY &#39;Carl Shaw&#39;
ON &#39;2017-01-26T07:30:01&#39;
NOTE: &#39;The majority of embedded devices have flash based non-volatile storage rather than disk and very few use external swap.&#39;
NOTE: &#39;Maybe we need to emphasise that sensitive data stored to non-volatile storage needs to be protected with strong cryptography.&#39;
NOTE: &#39;SE/TEE should also be used for processing sensitive data and not just for storing it so that it is isolated as much as possible.&#39;]
disk. If hardware security element (SE) or Trusted Execution Environment (TEE) is available, it is recommended to utilize such features for storing sensitive data. Otherwise, use of strong cryptography should be evaluated to protect the data.

If possible, all sensitive data in clear-text should be ephemeral by nature and reside in a volatile memory only.



**Noncompliant** [**Hardcoded Password**](https://www.owasp.org/index.php/Use_of_hard-coded_password) **Example:**

int VerifyAdmin(char \*password) {

  if (strcmp(password, &quot;Mew!&quot;)) {
    printf(&quot;Incorrect Password!\n&quot;);
    return 0;
  }

  printf(&quot;Entering Diagnostic Mode\n&quot;);
  return 1;
}

**Noncompliant** [**Storing sensitive data to disk**](https://www.securecoding.cert.org/confluence/display/c/MEM06-C.+Ensure+that+sensitive+data+is+not+written+out+to+disk) **Example:**

In this noncompliant code example, sensitive information is supposedly stored in the dynamically allocated buffer, secret, which is processed and eventually cleared by a call to memset\_s(). The memory page containing secret can be swapped out to disk. If the program crashes before the call to memset\_s() completes, the information stored in secret may be stored in the core dump.

char \*secret;

secret = (char \*)malloc(size+1);

if (!secret) {

  /\* Handle error \*/

}

/\* Perform operations using secret... \*/

memset\_s(secret, &#39;\0&#39;, size+1);

free(secret);

secret = NULL;

To prevent the information from being written to a core dump, the size of core dumps that the program will generate should be set to 0 using setrlimit():

#include &lt;sys/resource.h&gt;

/\* ... \*/

struct rlimit limit;

limit.rlim\_cur = 0;

limit.rlim\_max = 0;

if (
#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-02-01T00:36:48&#39;
NOTE: &#39;I think it would be fair to add a section like that down the line&#39;]

#
[ANNOTATION:

BY &#39;Carl Shaw&#39;
ON &#39;2017-02-01T00:36:48&#39;
NOTE: &#39;Not related to this section, but should a section be added on how to constrain an embedded application?&#39;
NOTE: &#39;e.g. limit process resources using setrlimit() or limit it&#39;s capabilities / access to file system / etc.&#39;]
setrlimit(RLIMIT\_CORE, &amp;limit) != 0) {

    /\* Handle error \*/

}

char \*secret;

secret = (char \*)malloc(size+1);

if (!secret) {

  /\* Handle error \*/

}

/\* Perform operations using secret... \*/

memset\_s(secret, &#39;\0&#39;, size+1);

free(secret);

secret = NULL;

Alternatively, the use of mlock() can be used to prevent paging by locking memory in place. This compliant solution not only disables the creation of core files but also ensures that the buffer is not swapped to hard disk:

#include &lt;sys/resource.h&gt;

/\* ... \*/

struct rlimit limit;

limit.rlim\_cur = 0;

limit.rlim\_max = 0;

if (setrlimit(RLIMIT\_CORE, &amp;limit) != 0) {

    /\* Handle error \*/

}

long pagesize = sysconf(\_SC\_PAGESIZE);

if (pagesize == -1) {

  /\* Handle error \*/

}

char \*secret\_buf;

char \*secret;

secret\_buf = (char \*)malloc(size+1+pagesize);

if (!secret\_buf) {

  /\* Handle error \*/

}

/\* mlock() may require that address be a multiple of PAGESIZE \*/

secret = (char \*)((((intptr\_t)secret\_buf + pagesize - 1) / pagesize) \* pagesize);

if (mlock(secret, size+1) != 0) {

    /\* Handle error \*/

}

/\* Perform operations using secret... \*/

memset\_s(secret\_buf, &#39;\0&#39;, size+1+pagesize);

if (munlock(secret, size+1) != 0) {

    /\* Handle error \*/

}

secret = NULL;

free(secret\_buf);

secret\_buf = NULL;

**Considerations:**

- Do not hardcode Certificates across product lines
- Do not hardcode passwords across product lines
- Do not store secrets in an unprotected storage location or external storage including within an EEPROM or flash.

Additional References

- [https://cwe.mitre.org/data/definitions/259.html](https://cwe.mitre.org/data/definitions/259.html)
- [https://cwe.mitre.org/data/definitions/798.html](https://cwe.mitre.org/data/definitions/798.html)
- [https://cwe.mitre.org/data/definitions/321.html](https://cwe.mitre.org/data/definitions/321.html)
- [CWE-321: Use of Hard-coded Cryptographic Key - CVE-2013-6952](https://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2013-6952)
  - [http://www.ioactive.com/pdfs/IOActive\_Belkin-advisory-lite.pdf](http://www.ioactive.com/pdfs/IOActive_Belkin-advisory-lite.pdf)

5.Identity Management

#
[ANNOTATION:

BY &#39;Carl Shaw&#39;
ON &#39;2017-01-26T07:47:26&#39;
NOTE: &#39;Not running everything at the highest privilege level (i.e. &quot;root&quot;) would be good to mention explicitly.  It&#39;s one of the worst common problems in embedded devices.&#39;]
User accounts within an embedded device should not be static in nature. Features that allow
#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T00:33:15&#39;
NOTE: &#39;Definitely will add such verbiage. I have seen some embedded devices that do not give you the ability to change passwords/pins/paraphrases  for reasons that I never understood.&#39;]

#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-21T00:33:15&#39;
NOTE: &#39;Not just separate users, and we need to change the wording to emphasis that we have listed only a few possible scenarios, but the end-user(s) should be able to change the passwords / passphrases for the built-in user accounts.&#39;]
separation of user accounts for internal web management, internal console access, as well as remote web management and remote console access should be available to prevent from automated malicious
#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-13T05:30:30&#39;
NOTE: &#39;Are you suggesting we insert a few column table for the use cases mentioned ? Can you clarify how we can approach this and incorporate your suggestion?&#39;]

#
[ANNOTATION:

BY &#39;Thomas Donahoe&#39;
ON &#39;2017-01-13T05:30:30&#39;
NOTE: &#39;Need to separate out use cases; Admin, Operational, Maintenance for identity controls. Your considerations may change based on each scenario.&#39;]
attacks.

**Considerations:**

-
●●
#
[ANNOTATION:

BY &#39;Robert Dobson&#39;
ON &#39;2017-01-27T21:36:12&#39;
NOTE: &#39;Maybe we could consider a solution which enables you to securely update user login credentials remotely&#39;]
Static passwords utilized for web management and terminal access across product lines should not be used, or be removed as part of the release process.
-
●●
#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-21T00:49:06&#39;
NOTE: &#39;I see - it could be applicable to devices that are acting as AP, or capable to act as AP. Maybe:&#39;
NOTE: &#39;a/ make the statement more generic to account for other settings (as applicable to the device) that may have security implication?&#39;
NOTE: &#39;b/ move the consideration to a different section dealing with hardening of the device?&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T00:29:49&#39;
NOTE: &#39;Before devices are deployed and packaged, a series of scripts are ran to ensure the proper WPA2 and WPS passwords or pins are in fact created as well as work properly. A long argument within embedded devices have been that it is too difficult to change longstanding existing processes within manufacturing scripts due to its dependance and downstream issues but in reality it is that lack of change as well as conformity within a companies culture. This was my experience working with a well known consumer manufacture.&#39;]

#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-21T00:49:06&#39;
NOTE: &#39;What does it mean?&#39;]
Pre-production account validation scripts should be adjusted in a similar fashion to those that validate WIFI and WPS passwords if applicable.
- Implement remote login and local login account features for users.
- Separation of users for SSH login and Admin login
-
●●Remote login should implement a temporary account lockout
#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T00:39:12&#39;
NOTE: &#39;id say temporary will suffice. Depending on the context of the embedded device, i do think it would be wise to put forth protections from account brute forcing attempts for remote login into a device.&#39;]

#
[ANNOTATION:

BY &#39;Anonymous&#39;
ON &#39;2017-01-21T00:39:12&#39;
NOTE: &#39;temporary or permanent ? is it wise to advise some sort of brute force delay protection where every failure extends the delay for the next attempt?&#39;]
threshold preventing from automated brute force attacks.
- For web management interface, ensure Session IDs are not in the URL.
- Ensure usernames and passwords are not sent over insecure protocols (e.g. HTTP, FTP and Telnet).
- Password complexity policies should be enforced to discourage easy to guess passwords such as &quot;Password1&quot;.
- Ensure EEPROMs are password protected enforcing complexity requirements.

Additional References

- [FTC Charges D-Link Put Consumers&#39; Privacy at Risk Due to the Inadequate Security of Its Computer Routers and Cameras](https://www.ftc.gov/news-events/press-releases/2017/01/ftc-charges-d-link-put-consumers-privacy-risk-due-inadequate)
- [https://www.owasp.org/index.php/Testing\_Identity\_Management](https://www.owasp.org/index.php/Testing_Identity_Management)
- [https://www.owasp.org/images/6/67/OWASPApplicationSecurityVerificationStandard3.0.pdf](https://www.owasp.org/images/6/67/OWASPApplicationSecurityVerificationStandard3.0.pdf) (Page 26-31)



6. Embedded Framework and C-Based Toolchain Hardening

While configuring firmware builds, modify Busybox, embedded frameworks, and toolchains alike to only libraries and functions that are being utilized. Embedded Linux build systems such as Buildroot, Yocto and others typically perform this task. Removal of known insecure libraries and protocols such as Telnet not only minimizes attack entry points in firmware builds, but also provides a secure-by-design approach to building software in efforts to thwart potential security threats.

**Hardening a library** [**Example**](https://www.owasp.org/index.php/C-Based_Toolchain_Hardening) **:  ** It is known that [compression is insecure](http://arstechnica.com/security/2012/09/crime-hijacks-https-sessions/) (amongst others), [SSLv2 is insecure](http://www.schneier.com/paper-ssl-revised.pdf), [SSLv3 is insecure](http://www.yaksman.org/~lweith/ssl.pdf), as well as early versions of TLS . In addition, suppose you don&#39;t use hardware and engines, and only allow static linking. Given the knowledge and specifications, you would configure the OpenSSL library as follows:

$ Configure darwin64-x86\_64-cc -no-hw -no-engine -no-comp -no-shared -no-dso -no-ssl2 -no-ssl3 --openssldir=



**Selecting one shell Example** : Utilizing buildroot, the screenshot below demonstrates only one Shell being enabled, bash. (_Note: Buildroot examples are shown below but there are other ways to accomplish the same configuration with other embedded Linux build systems._)


**Hardening Services Example** : The screenshot below shows openssh enabled but not FTP daemons proftpd and pure-ftpd. Only enable FTP if TLS is to be utilized. For example, proftpd and pureftpd require custom compilation to use TLS with mod\_tls for proftpd and passing &quot;./configure --with-tls&quot;  for pureftpd.


**Considerations (****Disclaimer****: The List below is non-exhaustive):**

- Ensure services such as SSH have a secure password created
- Remove unused language interpreters such as: perl, python, lua
- Remove dead code from unused library functions
- Remove unused shell interpreters such as: ash, dash, zsh
  - Review /etc/shell
- Remove legacy insecure daemons which includes but not limited to: Telnet, FTP, TFTP
- Utilize tools such as [Lynis](https://raw.githubusercontent.com/CISOfy/lynis/master/lynis) for hardening auditing and suggestions
  - wget --no-check-certificate  https://github.com/CISOfy/lynis/archive/master.zip &amp;&amp; unzip master.zip &amp;&amp; cd lynis-master/ &amp;&amp; bash lynis audit system
    - ■■Review the report in: /var/log/lynis.log
- Perform iterative threat model exercises with developers as well as relative stakeholders on software running on the embedded device.

Additional References

- [https://www.owasp.org/index.php/C-Based\_Toolchain\_Hardening](https://www.owasp.org/index.php/C-Based_Toolchain_Hardening)
- [https://www.bulkorder.ftc.gov/system/files/publications/pdf0199-carefulconnections-buildingsecurityinternetofthings.pdf](https://www.bulkorder.ftc.gov/system/files/publications/pdf0199-carefulconnections-buildingsecurityinternetofthings.pdf)
- [http://isa99.isa.org/Public/Documents/ISA-62443-4-1-WD.pdf](http://isa99.isa.org/Public/Documents/ISA-62443-4-1-WD.pdf) (page 34-38)
- [https://events.linuxfoundation.org/sites/events/files/slides/belloni-petazzoni-buildroot-oe\_0.pdf](https://events.linuxfoundation.org/sites/events/files/slides/belloni-petazzoni-buildroot-oe_0.pdf) - Details on buildroot and yocto
- [http://elinux.org/Toolchains](http://elinux.org/Toolchains)
- [https://download.pureftpd.org/pub/pure-ftpd/doc/README.TLS](https://download.pureftpd.org/pub/pure-ftpd/doc/README.TLS)
- [http://www.proftpd.org/docs/howto/TLS.html](http://www.proftpd.org/docs/howto/TLS.html)
- [https://www.owasp.org/index.php/Application\_Threat\_Modeling](https://www.owasp.org/index.php/Application_Threat_Modeling)
- [GNU C Library Vulnerability in Industrial Products](http://www.siemens.com/cert/pool/cert/siemens_security_advisory_ssa-301706.pdf)
- [Linux Exploit Quick Listing](http://www.kmbl.us/les/working.php)



7.
#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-18T04:22:03&#39;
NOTE: &#39;During development what ever is done is not really the issue. The challenge is in deployment phase. IoT devices communicates and that what need to be controlled.&#39;
NOTE: &#39;Fire-walling is a great simple solution to reduce the surface of attack. It does not fix any more that that is already quite a lot.&#39;
NOTE: &#39;To reduce other access in AGL we use a Mandatory Access control. It&#39;s a powerful tool but come only with Linux OS class.&#39;]

#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-18T00:44:22&#39;
NOTE: &#39;Hi- Can you elaborate on setting a firewall with regards to network interfaces? In what stage of developing an embedded device are you referring to? While the device is in production or when its being deployed from the factory and verifying debug interfaces before shipment? Or general  ipchains and iptable rule settings before shipping to production?&#39;]

#
[ANNOTATION:

BY &#39;Dominig Ar Foll&#39;
ON &#39;2017-01-18T04:22:03&#39;
NOTE: &#39;Most use interface to access a device is the Network.&#39;
NOTE: &#39;Setting a firewall is a must have. This should be included.&#39;]
Usage of Debugging Code and Interfaces

It is important to ensure all unnecessary pre-production build code as well as dead/unused code has been removed prior to firmware release to all market segments. This includes but is not limited to potential &quot;backdoor code&quot; and root privilege accounts that may have been left by parties such as Original Design Manufacturers (ODM) and Third-Party contractors. Typically this falls in scope for Original Equipment Manufacturers (OEM) to perform via reverse engineering of binaries. This should also require ODMs to sign Master Service Agreements (MSA) insuring that either no &quot;backdoor code&quot; is included and that all code has been reviewed for software security vulnerabilities holding all Third-Party developers accountable for devices that are mass deployed into the market.

**Considerations (****Disclaimer****: The List below is non-exhaustive):**

- Remove backdoor accounts used for debugging, deployment verification and/or customer support purposes.
- Ensure third party libraries and binary images are reviewed for backdoors by staff before market deployment.
  - Tools such as Binwalk, Firmadyne, IDA pro, radare2, Firmware Mod Toolkit (FMK),  and various other tools listed in the additional references (#4) should be utilized for firmware analysis.

Additional References

- [https://www.owasp.org/index.php/Leftover\_Debug\_Code](https://www.owasp.org/index.php/Leftover_Debug_Code)
- [https://cwe.mitre.org/data/definitions/489.html](https://cwe.mitre.org/data/definitions/489.html)
- [http://www.kb.cert.org/vuls/id/419568](http://www.kb.cert.org/vuls/id/419568)
- [Embedded Device Firmware Analysis Tools](https://www.owasp.org/index.php/OWASP_Embedded_Application_Security#tab=Embedded_Device_Firmware_Analysis_Tools)



8.
#
[ANNOTATION:

BY &#39;Robert Dobson&#39;
ON &#39;2017-01-27T21:30:42&#39;
NOTE: &#39;Transport Level Security is an interesting one.If you look at alot of network topologies then i think TLS can be limiting. Data is encrypted from client device to edge of server, data is then clear text at rest in a server. If you look at MQTT as an example, MQTT uses a broker which may sit within a cloud environment. So data would go encrypted using TLS from client device to the server where the broker is. Beyond the broker server there is then a challenge to secure the data to the forwarding location and ultimately data storage. Also, there is a significant overhead in installing certificates in the manufacture time and also no real way to renew these certificates post deploymen...  an automated approach would be better here. Maybe there should be some discussion over automated security solution which is agnositc to any communications architecture.&#39;]
Transport Layer Security

Ensure all methods of communication are utilizing industry standard encryption configurations for [TLS](https://www.securecoding.cert.org/confluence/display/c/API10-C.+APIs+should+have+security+options+enabled+by+default). The use of TLS ensures that all data remains confidential and untampered with while in transit. Utilize free certificate authority services such as [Let&#39;s Encrypt](https://letsencrypt.org/) if the embedded device utilizes domain names.

[**Example**](http://fm4dd.com/openssl/certverify.htm) **of how to perform a basic certificate validation against a root certificate authority, using the OpenSSL library functions. :**

#include &lt;openssl/bio.h&gt;
#include &lt;openssl/err.h&gt;
#include &lt;openssl/pem.h&gt;
#include &lt;openssl/x509.h&gt;
#include &lt;openssl/x509\_vfy.h&gt;

int main() {

  const char ca\_bundlestr[] = &quot;./ca-bundle.pem&quot;;
  const char cert\_filestr[] = &quot;./cert-file.pem&quot;;

  BIO              \*certbio = NULL;
  BIO               \*outbio = NULL;
  X509          \*error\_cert = NULL;
  X509                \*cert = NULL;
  X509\_NAME    \*certsubject = NULL;
  X509\_STORE         \*store = NULL;
  X509\_STORE\_CTX  \*vrfy\_ctx = NULL;
  int ret;

  /\* ---------------------------------------------------------- \*
   \* These function calls initialize openssl for correct work.  \*
   \* ---------------------------------------------------------- \*/
  OpenSSL\_add\_all\_algorithms();
  ERR\_load\_BIO\_strings();
  ERR\_load\_crypto\_strings();

  /\* ---------------------------------------------------------- \*
   \* Create the Input/Output BIO&#39;s.                             \*
   \* ---------------------------------------------------------- \*/
  certbio = BIO\_new(BIO\_s\_file());
  outbio  = BIO\_new\_fp(stdout, BIO\_NOCLOSE);

  /\* ---------------------------------------------------------- \*
   \* Initialize the global certificate validation store object. \*
   \* ---------------------------------------------------------- \*/
  if (!(store=X509\_STORE\_new()))
     BIO\_printf(outbio, &quot;Error creating X509\_STORE\_CTX object\n&quot;);

  /\* ---------------------------------------------------------- \*
   \* Create the context structure for the validation operation. \*
   \* ---------------------------------------------------------- \*/
  vrfy\_ctx = X509\_STORE\_CTX\_new();

  /\* ---------------------------------------------------------- \*
   \* Load the certificate and cacert chain from file (PEM).     \*
   \* ---------------------------------------------------------- \*/
  ret = BIO\_read\_filename(certbio, cert\_filestr);
  if (! (cert = PEM\_read\_bio\_X509(certbio, NULL, 0, NULL))) {
    BIO\_printf(outbio, &quot;Error loading cert into memory\n&quot;);
    exit(-1);
  }

  ret = X509\_STORE\_load\_locations(store, ca\_bundlestr, NULL);
  if (ret != 1)
    BIO\_printf(outbio, &quot;Error loading CA cert or chain file\n&quot;);

  /\* ---------------------------------------------------------- \*
   \* Initialize the ctx structure for a verification operation: \*
   \* Set the trusted cert store, the unvalidated cert, and any  \*
   \* potential certs that could be needed (here we set it NULL) \*
   \* ---------------------------------------------------------- \*/
  X509\_STORE\_CTX\_init(vrfy\_ctx, store, cert, NULL);

  /\* ---------------------------------------------------------- \*
   \* Check the complete cert chain can be build and validated.  \*
   \* Returns 1 on success, 0 on verification failures, and -1   \*
   \* for trouble with the ctx object (i.e. missing certificate) \*
   \* ---------------------------------------------------------- \*/
  ret = X509\_verify\_cert(vrfy\_ctx);
  BIO\_printf(outbio, &quot;Verification return code: %d\n&quot;, ret);

  if(ret == 0 || ret == 1)
  BIO\_printf(outbio, &quot;Verification result text: %s\n&quot;,
             X509\_verify\_cert\_error\_string(vrfy\_ctx-&gt;error));

  /\* ---------------------------------------------------------- \*
   \* The error handling below shows how to get failure details  \*
   \* from the offending certificate.                            \*
   \* ---------------------------------------------------------- \*/
  if(ret == 0) {
    /\*  get the offending certificate causing the failure \*/
    error\_cert  = X509\_STORE\_CTX\_get\_current\_cert(vrfy\_ctx);
    certsubject = X509\_NAME\_new();
    certsubject = X509\_get\_subject\_name(error\_cert);
    BIO\_printf(outbio, &quot;Verification failed cert:\n&quot;);
    X509\_NAME\_print\_ex(outbio, certsubject, 0, XN\_FLAG\_MULTILINE);
    BIO\_printf(outbio, &quot;\n&quot;);
  }

  /\* ---------------------------------------------------------- \*
   \* Free up all structures                                     \*
   \* ---------------------------------------------------------- \*/
  X509\_STORE\_CTX\_free(vrfy\_ctx);
  X509\_STORE\_free(store);
  X509\_free(cert);
  BIO\_free\_all(certbio);
  BIO\_free\_all(outbio);
  exit(0);
}

**Considerations (****Disclaimer****: The List below is non-exhaustive):**

- Use only TLS 1.2 and higher for new products.
- If possible, consider using mutual-authentication to authenticate both end-points.
- Validate the certificate public key, hostname, and [chain](http://fm4dd.com/openssl/certverify.htm).
- Ensure certificate and their chains use SHA256 for signing
- Disable deprecated SSL and early TLS versions
- Disable deprecated, NULL and weak cipher suites
- Ensure private key and certificates are stored securely - e.g. Secure Environment or Trusted Execution Environment, or protected using strong cryptography.
- Keep certificates updated with up to date secure configurations.
- Ensure proper certificate update features are available upon expiration
-
●●
#
[ANNOTATION:

BY &#39;Aaron Guzman&#39;
ON &#39;2017-01-21T01:25:14&#39;
NOTE: &#39;id say if its a public facing embedded device with a domain name, it can still be tested via ssllabs.. What do you think? For example, if I get the external domain name of my home IP address and have remote management enabled, ssllabs will be able to scan your device&#39;s TLS config.. I should suggest sslscan, nmap --script ssl-enum-ciphers.nse , TestSSLServer.jar and sslyze for alternatives as well.&#39;]

#
[ANNOTATION:

BY &#39;John Markh&#39;
ON &#39;2017-01-21T01:25:14&#39;
NOTE: &#39;This is more applicable to the &quot;web&quot; back-end, not the application embedded.X&#39;]
Verify TLS configurations utilizing services such as [ssllabs.com](https://www.ssllabs.com)

**Other Example(s):**

To utilize TLS, there are other options besides OpenSSL. A non-exhaustive list is below.

Formerly PolarSSL, a list of projects using mbed TLS can be found at:

- [https://tls.mbed.org/kb/generic/projects-using-mbedtls](https://tls.mbed.org/kb/generic/projects-using-mbedtls)

- [https://tls.mbed.org/](https://tls.mbed.org/)

Examples of implementation can be found at

- [https://tls.mbed.org/kb/how-to/mbedtls-tutorial](https://tls.mbed.org/kb/how-to/mbedtls-tutorial)

Formerly CyaSSL, wolfSSL and a list of projects using wolfSSL can be found at:

- [https://www.wolfssl.com/wolfSSL/wolfssl-embedded-ssl-case-studies.html](https://www.wolfssl.com/wolfSSL/wolfssl-embedded-ssl-case-studies.html)
- [https://www.wolfssl.com/wolfSSL/Home.html](https://www.wolfssl.com/wolfSSL/Home.html)

Examples of implementation can be found at:

- [https://github.com/wolfSSL/wolfssl-examples](https://github.com/wolfSSL/wolfssl-examples)

Additional References

- [https://letsencrypt.org/](https://letsencrypt.org/)
- [https://community.letsencrypt.org/t/certificate-for-embedded-device-without-a-domain-name/2372](https://community.letsencrypt.org/t/certificate-for-embedded-device-without-a-domain-name/2372)
- [http://fm4dd.com/openssl/](http://fm4dd.com/openssl/)
- [https://www.engadget.com/2015/04/19/wink-home-automation-hub-bricked/](https://www.engadget.com/2015/04/19/wink-home-automation-hub-bricked/)









9. Usage of Data collection and Storage - Privacy

It is critical to limit the collection, storage, and sharing of both personally identifiable information (PII) as well as sensitive personal information (SPI). Leaked information such as Social Security Numbers can lead to customers being compromised which could have legal repercussions for manufacturers. If information of this nature must be gathered, it is important to follow the concepts of Privacy-by-Design.

**Considerations (****Disclaimer****: The List below is non-exhaustive):**

- Determine which PII/SPI is critical for device operation and if storage of the information required for business and/or operational purpose.
- Limit the duration of storage time to the shortest amount of time needed for device operation
- Ensure the information stored securely - i.e. in Secure Environment, or protected using strong cryptography.
- Provide transparency for customers by including details about what information is being collected, stored, and distributed via privacy policies.
- Provide a mechanism to allow the device owner to perform a factory reset to remove their personal data before transfer to another user or destruction.

Additional References

- [Privacy-by-design](https://www.ftc.gov/system/files/documents/reports/federal-trade-commission-staff-report-november-2013-workshop-entitled-internet-things-privacy/150127iotrpt.pdf)
- [https://ico.org.uk/for-organisations/guide-to-data-protection/privacy-by-design/](https://ico.org.uk/for-organisations/guide-to-data-protection/privacy-by-design/)
- [https://blog.varonis.com/privacy-design-cheat-sheet/](https://blog.varonis.com/privacy-design-cheat-sheet/)
- [https://www.ftc.gov/system/files/documents/plain-language/pdf0205-startwithsecurity.pdf](https://www.ftc.gov/system/files/documents/plain-language/pdf0205-startwithsecurity.pdf)

10. Third Party Code and Components

Following setup of the toolchain, it is important to ensure that the kernel, software packages, and third party libraries are updated to prevent from publicly known vulnerabilities. Software such as Rompager or embedded build tools such as Buildroot should be checked against vulnerability databases as well as their ChangeLogs to determine when and if an updated is needed. It is important to note this process should be tested by developers and/or QA teams prior to release builds as updates to embedded systems can cause issues with the operations of those systems.

**Retirejs in a JavaScript project directory Example:**

``$ retire .

Loading from cache: https://raw.githubusercontent.com/RetireJS/retire.js/master/repository/jsrepository.json

Loading from cache: https://raw.githubusercontent.com/RetireJS/retire.js/master/repository/npmrepository.json

/js/jquery-1.4.4.min.js

 ↳ jquery 1.4.4.min has known vulnerabilities: severity: medium; CVE: CVE-2011-4969; http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-4969 http://research.insecurelabs.org/jquery/test/ severity: medium; bug: 11290, summary: Selector interpreted as HTML; http://bugs.jquery.com/ticket/11290 http://research.insecurelabs.org/jquery/test/ severity: medium; issue: 2432, summary: 3rd party CORS request may execute; https://github.com/jquery/jquery/issues/2432 http://blog.jquery.com/2016/01/08/jquery-2-2-and-1-12-released/

/js/jquery-1.4.4.min.js

 ↳ jquery 1.4.4.min has known vulnerabilities: severity: medium; CVE: CVE-2011-4969; http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2011-4969 http://research.insecurelabs.org/jquery/test/ severity: medium; bug: 11290, summary: Selector interpreted as HTML; http://bugs.jquery.com/ticket/11290 http://research.insecurelabs.org/jquery/test/ severity: medium; issue: 2432, summary: 3rd party CORS request may execute; https://github.com/jquery/jquery/issues/2432 http://blog.jquery.com/2016/01/08/jquery-2-2-and-1-12-released/

/javascript/vendor/jquery-1.9.1.min.js

 ↳ jquery 1.9.1.min has known vulnerabilities: severity: medium; issue: 2432, summary: 3rd party CORS request may execute; https://github.com/jquery/jquery/issues/2432 http://blog.jquery.com/2016/01/08/jquery-2-2-and-1-12-released/

/javascript/vendor/jquery-migrate-1.1.1.min.js

 ↳ jquery-migrate 1.1.1.min has known vulnerabilities: severity: medium; release: jQuery Migrate 1.2.0 Released, summary: cross-site-scripting; http://blog.jquery.com/2013/05/01/jquery-migrate-1-2-0-released/ severity: medium; bug: 11290, summary: Selector interpreted as HTML; http://bugs.jquery.com/ticket/11290 http://research.insecurelabs.org/jquery/test/

/javascript/vendor/moment.min.js

 ↳ moment.js 2.10.6 has known vulnerabilities: severity: low; summary: reDOS - regular expression denial of service; https://github.com/moment/moment/issues/2936 ``



**Considerations (****Disclaimer****: The List below is non-exhaustive):**

- Use of [js](https://github.com/RetireJS/retire.js) for JavaScript Libraries
  - Utilize [nsp](https://github.com/nodesecurity/nsp) for NodeJS packages
- Utilize tools such as [Lynis](https://raw.githubusercontent.com/CISOfy/lynis/master/lynis) for basic Kernel hardening auditing and suggestions
  - wget --no-check-certificate  https://github.com/CISOfy/lynis/archive/master.zip &amp;&amp; unzip master.zip &amp;&amp; cd lynis-master/ &amp;&amp; bash lynis audit system
    - ■■Review the report in: /var/log/lynis.log
  - **Note** : Lynis will bypass Kernel checks if a Linux kernel is not in use. The following error message will be in the logs: &quot;Skipped test KRNL-5695 (Determine Linux kernel version and release number) Reason to skip: Incorrect guest OS (Linux only)&quot;
- Utilize package managers (opkg, ipkg, etc.. ) or custom update mechanisms for misc libraries within the toolchain
- [R](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [v](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)i [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)wc [h](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)a [n](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)g [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)l [o](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)g [s](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [o](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)ft [o](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)o [l](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)c [h](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)a [i](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)n [s](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf),s [o](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)f [t](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)w [a](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)r [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [p](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)a [c](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)k [a](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)g [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)s [,](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [a](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)n [d](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [l](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)i [b](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)r [a](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)r [i](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [s](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [t](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)ob [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)t [t](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [r](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [d](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [t](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [r](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)m [i](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)n [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [i](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)fau [p](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)d [a](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)t [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf) [n](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)e [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)d [e](http://mis.fortunecook.ie/misfortune-cookie-tr069-protection-whitepaper.pdf)d
- Ensure the implementation of embedded build systems such as Yocto and Buildroot are set up in a way that allows for the update of all included packages

Additional References

- [https://www.kb.cert.org/vuls/id/922681](https://www.kb.cert.org/vuls/id/922681)
- [https://www.kb.cert.org/vuls/id/561444](https://www.kb.cert.org/vuls/id/561444)
- [https://buildroot.org/downloads/manual/manual.html#faq-no-binary-packages](https://buildroot.org/downloads/manual/manual.html#faq-no-binary-packages)
- [https://wiki.yoctoproject.org/wiki/Security](https://wiki.yoctoproject.org/wiki/Security)







Aaron Guzman @scriptingxss

Alex Lafrenz

Contributors

Insert your name below if you have contributed and would like to be credited.

Jim Manico