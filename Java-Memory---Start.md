# Introduction

I will provide some code, and some brief&critical information. For more detail, pls google it.


# What's on thread stack, and heap

Explain below code, what's on stack, and what's on heap
```
public class StackOrHeap{
    class Something{
       private int f1 = 5;    
    }
    public static void main(String[] args){
        Thread t = new Thread(new Runnable(){
            public void run(){
              java.util.concurrent.TimeUnit.SECONDS.sleep(5);
              byte[] someData = new byte[100];
              int x = 5;
              Something s = new Sometime();
              //PLS explain, NOW what's on stack, and what's on heap
            }
        });

    }


}

```


You have to know what's thread stack, and what's heap. You can find many memory layout diagram, e.g.
![JVM-Architecture.png](http://www.javainterviewpoint.com/wp-content/uploads/2016/01/JVM-Architecture.png)