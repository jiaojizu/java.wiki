## 多线程的创建方式
### 继承Thread类
```java
public static void main(String[] args) {
        MyThread thread = new MyThread();
        thread.setName("my_thread_name");
        thread.start();
    }

    static class MyThread extends Thread{
        @Override
        public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }
```
### 实现Runnable接口
使用场景：因为java不能多继承，如果一个类已经继承了其他类，可以实现一个Runnable
```java
public static void main(String[] args) {
        Thread thread = new Thread(new MyRunnable());
        thread.setName("my_runnable_thread_name");
        thread.start();
    }   

    static class MyRunnable implements Runnable{
        @Override
        public void run() {
            System.out.println(Thread.currentThread().getName());
        }
    }
```
3. 使用ExecutorService
ExecutorService是采用线程池的方式创建线程，并且可以创建一个带返回值的线程

