import java.util.concurrent.locks.Condition;
import java.util.concurrent.locks.ReentrantLock;

public class Main2 {
    public static void main(String[] args) throws InterruptedException {
        SharedClass sharedClass = new SharedClass();

        WaitThread waitThread = new WaitThread(sharedClass);
        WaitThread waitThread2 = new WaitThread(sharedClass);
        SignalThread signalThread = new SignalThread(sharedClass);

        waitThread.setName("대기1");
        waitThread2.setName("대기2");
        signalThread.setName("신호1");
        
        waitThread.start();
        //waitThread2.start();
        
        Thread.sleep(2000);
        
        signalThread.start();
    }

    public static class SharedClass{
        public String loginId;
        public ReentrantLock lock = new ReentrantLock();
        public Condition condition = lock.newCondition();

        public synchronized void add() throws InterruptedException {
            System.out.println("add 1111 ");
            wait();
            System.out.println("add 2222 ");
        }

        public synchronized void remove(){
            System.out.println("remove 1111 ");
            notifyAll();
            System.out.println("remove 2222 ");
        }
    }

    public static class WaitThread extends Thread{
        SharedClass sharedClass;
        ReentrantLock lock;
        Condition condition;

        public WaitThread(SharedClass sharedClass) {
            this.sharedClass = sharedClass;
            this.lock = sharedClass.lock;
            this.condition = sharedClass.condition;
        }

        @Override
        public void run() {
            lock.lock();
            try{
                System.out.println("락!!!!" + getName());
                while(sharedClass.loginId == null){
                    System.out.println("신호 대기 상태 진입 전 " + this.getName());
                    condition.await();
                    sharedClass.add();

                    System.out.println("Thread Sleep " + this.getName());
                    Thread.sleep(2000);
                }
            } catch (Exception e) {
                e.printStackTrace();
            } finally {
                System.out.println("깨어나서 언락 " + getName());
                lock.unlock();
            }

            System.out.println("do Stuff!! " + getName());
        }
    }

    public static class SignalThread extends Thread{
        SharedClass sharedClass;
        ReentrantLock lock;
        Condition condition;

        public SignalThread(SharedClass sharedClass) {
            this.sharedClass = sharedClass;
            this.lock = sharedClass.lock;
            this.condition = sharedClass.condition;
        }

        @Override
        public void run() {
            lock.lock();
            try{
                System.out.println("fkfkfkfkfkfk");
                sharedClass.loginId = "hihi";
                condition.signalAll();
                sharedClass.remove();
                System.out.println("signal() 호출!!!");
            } finally {
                lock.unlock();
            }
        }
    }
}

