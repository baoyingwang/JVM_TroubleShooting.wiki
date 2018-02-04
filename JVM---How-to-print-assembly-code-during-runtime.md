# Introduction

MAYBE you are interested what's the assembly code looks like, for the java program. This article will help to print those assembly codes. Then, you can take a close look.

# Steps to generate assemly code

##  get related dynamic hsdis libraries 

 WINDOWS, 
http://www.ssw.jku.at/General/Staff/LS/hsdis-i386.zip(it is mentioned in http://classparser.blogspot.dk/2010/03/hsdis-i386dll.html)
hsdis-amd64.dll (for 64 bit jvm) /hsdis-i386.dll (for 32bit  jvm)

Linux 
link:https://kenai.com/projects/base-hsdis/downloads(kennai is closed - July 19, 2017) (from http://m.blog.csdn.net/raintungli/article/details/9832783)
You can compile one yourself - see https://stackoverflow.com/questions/1503479/how-to-see-jit-compiled-code-in-jvm. It is very simple. I successfully did that.

## copy the libraries your jdk
where to copy
windows: same with your jvm.dll path : JDK_HOME/jre/bin/client and JDK_HOME/jre/bin/server
linux: same with your libjvm.so
e.g. jre/lib/amd64/server
wby@BaoyingUbuntu:~/program/jdk1.8.0_101_x64$ find . -name libjvm.so
./jre/lib/amd64/server/libjvm.so
wby@BaoyingUbuntu:~/program/jdk1.8.0_101_x64$ uname -a
Linux BaoyingUbuntu 4.4.0-72-generic #93-Ubuntu SMP Fri Mar 31 14:07:41 UTC 2017 x86_64 x86_64 x86_64 GNU/Linux
note: so文件改名为以lib为前缀的文件名，例如libhdis-amd64.so.  这好像是JVM的bug (http://mail.openjdk.java.net/pipermail/hotspot-dev/2011-July/004284.html)

2.  Run with -XX:+PrintAssembly
set PATH=C:\baoying.wang\program\jdk1.8.0_101_x86\bin;%PATH%
PATH=/c/baoying.wang/program/jdk1.8.0_101_x86/bin:$PATH
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -Xcomp -XX:CompileCommand=donti
nline,*Volatile.increase -XX:CompileCommand=compileonly,*Volatile.increase Volatile
Note on the arguments/parameters:
```
    Volatile is the my class. increase is a method of that. See the source code in the following section.
　  -XX:+PrintAssembly  , print Assembly
    -XX:+UnlockDiagnosticVMOptions, it is required for Production HotSpot 
    -Xcomp 让虚拟机以编译模式执行代码，这样代码可以偷懒，不需要执行足够次数来预热都能触发JIT编译。两个
    -XX:CompileCommand意思是让编译器不要内联increase()并且只编译increase()
```

More about parameters
From : http://m.blog.csdn.net/raintungli/article/details/9832783
```
+PrintAssembly print assembly code for bytecoded and native methods
+PrintNMethods print nmethods as they are generated
+PrintNativeNMethods print native method wrappers as they are generated
+PrintSignatureHandlers print native method signature handlers
+PrintAdapterHandlers print adapters (i2c, c2i) as they are generated
+PrintStubCode print stubs: deopt, uncommon trap, exception, safepoint, runtime support
+PrintInterpreter print interpreter code
使用这些参数需要首先打开参数
-XX:+UnlockDiagnosticVMOptions

PrintAssembly 打印JIT编译后的汇编
PrintInterpreter 打印解释的汇编


Filtering with only expected methods/class
-XX:CompileCommand=print,*MyClass.myMethod prints assembly for just one method
-XX:CompileCommand=option,*MyClass.myMethod,PrintOptoAssembly (debug build only) produces the old print command output
-XX:CompileCommand=option,*MyClass.myMethod,PrintNMethods produces method dumps
```


# Reference:
1. 执行篇：使用HSDIS插件分析JVM代码执行细节
http://icyfenix.iteye.com/blog/1228152

2. https://stackoverflow.com/questions/1503479/how-to-see-jit-compiled-code-in-jvm


# An example to generate assembly code and java bytecode(for cross check)
```
====Source Code====
/**
 *
 * java -XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -Xcomp -XX:CompileCommand=dontinline,*Volatile.increase -XX:CompileCommand=compileonly,*Volatile.increase Volatile
 *
 *
 */
public class Volatile
{
    private volatile int field = 0;
    public void increase(){
        field++;
    }
    public static void main(String[] args){
        Volatile ex = new Volatile();
        ex.increase();
    }
}
```

====Byte Code====
generate byte code for cross check
```
javap -verbose Volatile


D:\baoying_no_index\360CloudDisk_Compiling_Output\BaoyingCleanProject\bin>javap
-verbose Volatile
Compiled from "Volatile.java"
public class Volatile extends java.lang.Object
  SourceFile: "Volatile.java"
  minor version: 0
  major version: 50
  Constant pool:  BY: constant pool list all relate classes, methods, and fields. 
const #1 = class        #2;     //  Volatile
const #2 = Asciz        Volatile;
const #3 = class        #4;     //  java/lang/Object
const #4 = Asciz        java/lang/Object;
const #5 = Asciz        field;
const #6 = Asciz        I;
const #7 = Asciz        <init>;
const #8 = Asciz        ()V;
const #9 = Asciz        Code;
const #10 = Method      #3.#11; //  java/lang/Object."<init>":()V
const #11 = NameAndType #7:#8;//  "<init>":()V
const #12 = Field       #1.#13; //  Volatile.field:I
const #13 = NameAndType #5:#6;//  field:I
const #14 = Asciz       LineNumberTable;
const #15 = Asciz       LocalVariableTable;
const #16 = Asciz       this;
const #17 = Asciz       LVolatile;;
const #18 = Asciz       increase;
const #19 = Asciz       main;
const #20 = Asciz       ([Ljava/lang/String;)V;
const #21 = Method      #1.#11; //  Volatile."<init>":()V
const #22 = Method      #1.#23; //  Volatile.increase:()V
const #23 = NameAndType #18:#8;//  increase:()V
const #24 = Asciz       args;
const #25 = Asciz       [Ljava/lang/String;;
const #26 = Asciz       ex;
const #27 = Asciz       SourceFile;
const #28 = Asciz       Volatile.java;
BY: https://en.wikipedia.org/wiki/Java_bytecode_instruction_listings
{
public Volatile();
  Code:
  --BY: Stack=2 max Stack size.  
  --BY: Locals=1, it means the Slot capacity is 1. It contains 'this' only. 局部变量表。
  --BY: Args_size=1. only 'this' as default parameter.
   Stack=2, Locals=1, Args_size=1
   0:   aload_0  BY: push slot#0 ('this') to Stack.  after Stack: this
   1:   invokespecial   #10; //Method java/lang/Object."<init>":()V BY: invoke parent constructor. After Stack: empty
   4:   aload_0 BY: push slot#0 ('this') to Stack. Why again? A: it is required by the following(#6) putfield.(20150630)  After Stack: this
   5:   iconst_0 BY: push 0 to Stack. After Stack: (top)0, this (bottom)
   6:   putfield        #12; //Field field:I BY: assign field#12 with 0 (const #12 = Field       #1.#13; //  Volatile.field:I). After Stack: empty.
   9:   return
  LineNumberTable:
   line 9: 0
   line 11: 4
   line 9: 9
  LocalVariableTable:
   Start  Length  Slot  Name   Signature
   0      10      0    this       LVolatile;
//    public void increase(){
//        field++;
//    }
public void increase();
  Code:
   Stack=3, Locals=1, Args_size=1
   0:   aload_0  BY: push 'this' to Stack.  slot #0 is 'this'. why aload_0 is required?. A: It is used by the last ( line #7 put field) (20150630) . after: Stack:(top) this (bottom)
   1:   dup          BY: dup the top of the stack, why dup is required?. A: it is used  by the following(line #2) getfield. Although the getfile/putfied spec does not mention that it is required to put the 'this' side of the field, it is required! another example here http://cs.au.dk/~mis/dOvs/jvmspec/ref--18.html (20150630) after: Stack:(top)this, this (bottom)
   2:   getfield        #12; //Field field:I  BY: push the field #12 reference to Stack. after: Stack:(top)field #12, this(bottom)
   5:   iconst_1 BY: push 1 to Stack. Stack:(top)1, field #12, this, this(bottom)
   6:   iadd        BY: pop 2 values and push adding result back.. after: Stack:(top) value of field #12+1, this(bottom)
   7:   putfield        #12; //Field field:I  BY: pop 2 values, set field #12 value. after: Stack:(top) (bottom)
   10:  return
  LineNumberTable:
   line 14: 0
   line 15: 10
  LocalVariableTable:
   Start  Length  Slot  Name   Signature
   0      11      0    this       LVolatile;
//    public static void main(String[] args){
//        Volatile ex = new Volatile();
//        ex.increase();
//    }
//const #21 = Method      #1.#11; //  Volatile."<init>":()V
//const #22 = Method      #1.#23; //  Volatile.increase:()V
public static void main(java.lang.String[]);
  Code:
   Stack=2, Locals=2, Args_size=1
   0:   new     #1; //class Volatile BY: create a new Volatile object, after: Stack (top)ex(bottom)
   3:   dup   BY:after: Stack (top)ex,ex(bottom)
   4:   invokespecial   #21; //Method "<init>":()V BY:initialize ex, top popped for this instructino after: Stack (top)ex(bottom)
   7:   astore_1 BY: save ex to Slot #1 .after: Stack (top)ex(bottom)
   8:   aload_1 BY: save ex back to stack .after: Stack (top)ex(bottom).  Note, no change for stack, after astore_1 and aload_1, but the Slot #1 saved value 'ex' why it is required? Because the following invokation will take Slot. The Slot should prepare Slot[0] = this, Slot[1..m] as arguments. (20150630)
   9:   invokevirtual   #22; //Method increase:()V
   12:  return
  LineNumberTable:
   line 19: 0
   line 20: 8
   line 21: 12
  LocalVariableTable:
   Start  Length  Slot  Name   Signature
   0      13      0    args       [Ljava/lang/String;
   8      5      1    ex       LVolatile;
}
```

====assembly ====
note: I cannot generate same assembly output with the fcm hsdis
```
D:\baoying_no_index\360CloudDisk_Compiling_Output\BaoyingCleanProject\bin>java -
XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -Xcomp -XX:CompileCommand=donti
nline,*Volatile.increase -XX:CompileCommand=compileonly,*Volatile.increase Volat
ile> D:/Vol.txt

Java HotSpot(TM) Client VM warning: PrintAssembly is enabled; turning on DebugNonSafepoints to gain additional output
CompilerOracle: dontinline *Volatile.increase
CompilerOracle: compileonly *Volatile.increase
Loaded disassembler from C:\Program Files\Java\jdk1.6.0_24\jre\bin\client\hsdis-i386.dll
Decoding compiled method 0x009fc588:
Code:
[Disassembling for mach='i386']
[Entry Point]
  # {method} 'increase' '()V' in 'Volatile'
  #           [sp+0x20]  (sp of caller)
  0x009fc680: nop    
  0x009fc681: nop    
  0x009fc682: nop    
  0x009fc683: nop    
  0x009fc684: nop    
  0x009fc685: nop    
  0x009fc686: nop    
  0x009fc687: cmp    0x4(%ecx),%eax
  0x009fc68a: jne    0x009bcd40         ;   {runtime_call}
[Verified Entry Point]
  0x009fc690: mov    %eax,0xffffd000(%esp)
  0x009fc697: push   %ebp
  0x009fc698: sub    $0x18,%esp         ;*aload_0
                                        ; - Volatile::increase@0 (line 14)
  0x009fc69b: mov    0x8(%ecx),%esi     ;*getfield field
                                        ; - Volatile::increase@2 (line 14)
  0x009fc69e: inc    %esi
  0x009fc69f: mov    %esi,0x8(%ecx)
  0x009fc6a2: lock addl $0x0,(%esp)     ;*putfield field
                                        ; - Volatile::increase@7 (line 14)
  0x009fc6a7: add    $0x18,%esp
  0x009fc6aa: pop    %ebp
  0x009fc6ab: test   %eax,0x8c0100      ;   {poll_return}
  0x009fc6b1: ret    
  0x009fc6b2: nop    
  0x009fc6b3: nop    
  0x009fc6b4: mov    %fs:0x0,%esi
  0x009fc6bc: mov    0xfffffff4(%esi),%esi
  0x009fc6bf: mov    0x170(%esi),%eax
  0x009fc6c5: movl   $0x0,0x170(%esi)
  0x009fc6cf: movl   $0x0,0x174(%esi)
  0x009fc6d9: add    $0x18,%esp
  0x009fc6dc: pop    %ebp
  0x009fc6dd: jmp    0x009f9e80         ;   {runtime_call}
  0x009fc6e2: hlt    
  0x009fc6e3: hlt    
  0x009fc6e4: hlt    
  0x009fc6e5: hlt    
  0x009fc6e6: hlt    
  0x009fc6e7: hlt    
  0x009fc6e8: hlt    
  0x009fc6e9: hlt    
  0x009fc6ea: hlt    
  0x009fc6eb: hlt    
  0x009fc6ec: hlt    
  0x009fc6ed: hlt    
  0x009fc6ee: hlt    
  0x009fc6ef: hlt    
[Exception Handler]
[Stub Code]
  0x009fc6f0: call   0x009fb440         ;   {no_reloc}
  0x009fc6f5: push   $0x6dab09b4        ;   {external_word}
  0x009fc6fa: call   0x009fc6ff
  0x009fc6ff: pusha  
  0x009fc700: call   0x6d8b2aa0         ;   {runtime_call}
  0x009fc705: hlt    
[Deopt Handler Code]
  0x009fc706: push   $0x9fc706          ;   {section_word}
  0x009fc70b: jmp    0x009bd930         ;   {runtime_call}
```

## another examples here
https://github.com/baoyingwang/LibrariesEvaluation/blob/master/src/main/java/jvm/assembly/SimpleSum_for_PrintAssembly.java
https://github.com/baoyingwang/LibrariesEvaluation/blob/master/src/main/java/jvm/assembly/SimpleThread_for_PrintAssembly.java