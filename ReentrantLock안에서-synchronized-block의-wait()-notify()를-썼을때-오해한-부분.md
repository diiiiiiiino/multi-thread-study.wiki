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


위 코드에서 wait() 호출한 스레드의 락이 해제 되지 않아서 ReentrantLock과 상호작용으로 인해
notify()를 호출해도 영향이 없는줄 알았으나 자세히 살펴보니

condition.await();를 호출한 스레드에서 대기하고 있다가 SignalThread에서 lock.unlock()을 호출해야 
이어서 코드를 수행하는데 SignalThread의 sharedClass.remove()에서 이미 notifyAll()를 호출 하기 때문에
WaitThread에서 깨어난 후 add()를 하게되면 대기상태에 빠지게 된다.