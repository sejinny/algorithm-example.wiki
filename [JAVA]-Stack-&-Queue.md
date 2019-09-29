# 스택(Stack)
* 스택 개념 - 쌓아 올린 접시 떠올리기 
: LIFO(Last In First Out) 형식의 자료 구조 
나중에 삽입된(push) 데이터가 가장 먼저 삭제(pop)
> Stack<Integer> st = new Stack<Integer>();
* boolean empty() //해당 스택이 비어 있으면 true
* E peek()  //제일 (상단)마지막으로 저장된 요소를 반환
* E pop()  //제일 마지막으로 저장된 요소를 반환하고 삭제
* E push(E item) //해당 스택의 제일 상단에 전달된 요소를 삽입
* int search(Object o) //전달된 객체가 존재하는 위치의 인덱스를 반환, 제일 상단요소부터 1로 시작 
## Stack클래스 
```
import java.util.Stack;

public class stack_ex {
    public static void main(String[] args){
        Stack st= new Stack();
        st.push(1);
        st.push(2);
        st.push(3);
        st.push(7);
        System.out.println(st.search(2));
        System.out.println(st.peek());
        while(!s.isEmpty())
            System.out.println(st.pop());
        System.out.println(st);
    }
}
```
## 배열로 구현한 스택
```
//예제
interface Stack{
    boolean isEmpty();
    boolean isFull();
    void push(char item);
    char pop();
    char peek();
    void clear();
}
 
public class ArrayStack implements Stack {
    
    private int top;
    private int stackSize;
    private char stackArr[];
 
    // 스택을 생성하는 생성자
    public ArrayStack(int stackSize) {
        top = -1;    // 스택 포인터 초기화
        this.stackSize = stackSize;    // 스택 사이즈 설정
        stackArr = new char[this.stackSize];    // 스택 배열 생성
    }
    
    // 스택이 비어있는 상태인지 확인
    public boolean isEmpty() {
        // 스택 포인터가 -1인 경우 데이터가 없는 상태이므로 true 아닌 경우 false를 return
        return (top == -1);
    }
    
    // 스택이 가득찬 상태인지 확인
    public boolean isFull() {
        // 스택 포인터가 스택의 마지막 인덱스와 동일한 경우 true 아닌 경우 false를 return
        return (top == this.stackSize-1);
    }
    
    // 스택에 데이터를 추가
    public void push(char item) {
        if(isFull()) {
            System.out.println("Stack is full!");
        } else {             
            stackArr[++top] = item;    // 다음 스택 포인터가 가리키는 인덱스에 데이터 추가
            System.out.println("Inserted Item : " + item);
        }
    }
    
    // 스택의 최상위(마지막) 데이터 추출 후 삭제
    public char pop() {
        if(isEmpty()) {
            System.out.println("Deleting fail! Stack is empty!");
            return 0;
        } else { 
            System.out.println("Deleted Item : " + stackArr[top]);
            return stackArr[--top];
        }                
    }
    
    // 스택의 최상위(마지막) 데이터 추출
    public char peek() {
        if(isEmpty()) {
            System.out.println("Peeking fail! Stack is empty!");
            return 0;
        } else { 
            System.out.println("Peeked Item : " + stackArr[top]);
            return stackArr[top];
        }
    }
    
    // 스택 초기화
    public void clear() {
        if(isEmpty()) {
            System.out.println("Stack is already empty!");
        } else {
            top = -1;    // 스택 포인터 초기화
            stackArr = new char[this.stackSize];    // 새로운 스택 배열 생성
            System.out.println("Stack is clear!");
        }
    }
    
    // 스택에 저장된 모든 데이터를 출력
    public void printStack() {
        if(isEmpty()) {
            System.out.println("Stack is empty!");
        } else {
            System.out.print("Stack elements : ");
            for(int i=0; i<=top; i++) {
                System.out.print(stackArr[i] + " ");
            }
            System.out.println();
        }
    }
 
    public static void main(String args[]) {
        int stackSize = 5;
        ArrayStack arrStack = new ArrayStack(stackSize);
        
        arrStack.push('A');
        arrStack.printStack();
        
        arrStack.push('B');
        arrStack.printStack();
        
        arrStack.push('C');
        arrStack.printStack();
        
        arrStack.pop();
        arrStack.printStack();
        
        arrStack.pop();
        arrStack.printStack();
        
        arrStack.peek();
        arrStack.printStack();
        
        arrStack.clear();
        arrStack.printStack();
    }
    
}

//출처: https://freestrokes.tistory.com/82 [FREESTROKES' Develog]
```
# Queue
* 큐 개념: 버스정류장 버스 대기 줄 떠올리기
: FIFO(First In First Out) 형식의 자료구조
먼저 삽입(.add())된 자료가 가장 먼저 삭제(.poll())
> Queue<String> qu = new LinkedList<String>();
* boolean add(E e) // 해당 큐의 맨뒤에 전달된 요소 삽입, if 삽입 성공하면 true, if 이미 있다면 false 공간이 없어 실패하면 illegalStateException을 발생
* boolean offer(E e) // 해당 큐의 맨뒤에 전달된 요소 삽입, if 삽입 성공하면 true, if 이미 있다면 false , 예외처리 따로 없음
* E element() //해당 큐의 맨 앞(가장 먼저 저장 된)에 있는 요소를 반환
* E peek() // 맨앞 요소 반환
* E poll() //맨앞 요소 반환하고 삭제, 비어있다면 null반환
* E remove() //맨앞 요소 제거
## Queue 클래스 사용
```
import java.util.LinkedList;
import java.util.Queue;
public class queue_ex {
    public static void main(String[] args) {
        Queue<Integer> qu = new LinkedList<>();
        //Queue<String> qu = new LinkedList<String>();
        qu.add(1); // offer 메소드는 요소를 삽입
        qu.add(2);
        qu.offer(3);
        qu.add(7);
        System.out.println(qu.peek());
        System.out.println(qu.poll());
        System.out.println(qu.remove());
        System.out.println(qu.element());
        System.out.println(qu);
    }
}
```
## 연결리스트로 구현한 큐
```
// 큐의 기능을 정의한 인터페이스
interface QueueIF {
    boolean isEmpty();
    boolean isFull();
    void enqueue(String data);
    void dequeue();
    void peek();
    void clear();
}
 
// 큐를 구성하는 Node 클래스
class ListQueueNode {
    private String data;    // 데이터 저장 변수
    public ListQueueNode link;    // 다른 노드를 참조할 링크
     
    public ListQueueNode() {
        this.data = null;
        this.link = null;
    }
     
    public ListQueueNode(String data) {
        this.data = data;
        this.link = null;
    }
    
    public ListQueueNode(String data, ListQueueNode link) {
        this.data = data;
        this.link = link;
    }
    
    public String getData() {
        return this.data;
    }
}
 
public class ListQueue implements QueueIF {
    
    private ListQueueNode head;    // ListQueueNode 타입의 head 노드 인스턴스 변수
    private ListQueueNode front;    // 큐의 front 포인터
    private ListQueueNode rear;    // 큐의 rear 포인터
    private int queueSize;    // 큐 사이즈
    
    // 큐 생성자
    public ListQueue(int size) {
        head = null; // head 초기화
        front = null;    // front 포인터 초기화
        rear = null;    // rear 포인터 초기화
        this.queueSize = size;    // 큐 사이즈 초기화
    }
    
    // 큐가 비어있는 상태인지 확인
    public boolean isEmpty(){
        return (front == null && rear == null);
    }
    
    // 큐가 가득찬 상태인지 확인
    public boolean isFull() {
        // 큐 비어있을 경우 false return
        if(isEmpty()) {
            return false;
        } 
        // 큐 포인터가 null이 아닌 경우 count 계산
        else {
            int nodeCount = 0;    // 큐 노드 카운터
            ListQueueNode tempNode = head;    // tempNode에 head 할당
            
            while(tempNode.link != null) {
                ++nodeCount;
                tempNode = tempNode.link;    // 다음 노드를 참조
            }
            
            // 큐 사이즈와 노드 카운트가 동일한 경우 true return
            return (this.queueSize-1 == nodeCount);
        }
    }
    
    // 큐에 Node 삽입
    public void enqueue(String data) {
        ListQueueNode newNode = new ListQueueNode(data);    // 새로운 노드 생성
 
        // 큐가 가득 찼을 경우
        if(isFull()) {
            System.out.println("Queue is full!");
            return;
        } 
        // 큐가 비었을 경우
        else if(isEmpty()) {
            // front,rear 포인터가 null인 경우 새로운 노드를 참조하도록 함
            // 이 때 head도 함께 새로운 노드를 참조하도록 함 (head는 첫 노드를 참조하는 용도로만 사용을 제한)
            this.head = newNode;
            this.front = this.head;
            this.rear = this.head;
        } else {
            // rear 포인터의 노드(마지막 노드) link가 새로운 노드를 참조하도록 함.
            // 이후 rear 포인터는 새로 추가된 노드를 참조하도록 함.
            rear.link = newNode;
            rear = newNode;
        }
    }
    
    // 큐에서 Node 삭제
    public void dequeue() {
        ListQueueNode tempNode;
        
        // front 포인터가 null인 경우 모든 노드가 삭제되었으므로 return
        if(isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        }
        // front 포인터의 link가 null인 경우 (큐에 노드가 1개 남았을 경우)
        if(front.link == null) {
            // head와 front,rear 포인터에 null을 할당하여 남은 노드와의 연결을 끊고 초기화
            head = null;
            front = null;
            rear = null;
        } else {
            tempNode = front.link;    // tempNode는 front 포인터가 가리키는 노드의 다음 노드를 할당.
            head = tempNode;    // head가 tempNode를 참조하도록 함
            front.link = null;    // 기존에 front 포인터가 가리키는 노드의 link를 초기화하여 끊음
            front = head;    // front 포인터가 head(다음 노드)를 참조하도록 함
        }
    }
    
    // 큐의 첫번째 데이터 추출
    public void peek() {
        if(isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        } else {
            System.out.println(front.getData());
        }
    }
    
    // 큐 초기화
    public void clear() {
        if(isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        } else {
            // 큐의  head와 front,rear포인터 초기화
            head = null;
            front = null;
            rear = null;
        }
    }
    
    // 큐 Node 탐색
    public ListQueueNode searchNode(String data) {
        ListQueueNode tempNode = this.front;    // temp 노드에 front 포인터가 가리키는 노드를 할당.
        
        // temp 노드가 null이 아닐 때까지 반복하여 탐색
        while(tempNode != null) {
            // 주어진 데이터와 temp 노드의 데이터가 일치할 경우 해당 temp 노드를 return
            if(data.equals(tempNode.getData())) {
                return tempNode;
            } else {
                // 데이터가 일치하지 않을 경우 temp 노드에 다음 노드 할당.
                tempNode = tempNode.link;
            }
        }
        
        return tempNode;
    }
    
    // 큐에 저장된 모든 데이터를 출력
    public void printListQueue() {
        if(isEmpty()) {
            System.out.println("Queue is empty!");
            return;
        } else {
            ListQueueNode tempNode = this.front;    // tempNode에 head가 가리키는 첫번째 노드를 할당
            
            // tempNode가 null이 아닐 때까지 반복하여 출력
            while(tempNode != null) {
                System.out.print(tempNode.getData() + " ");
                tempNode = tempNode.link;    // temp 노드에 다음 노드(tempNode.link) 할당.
            }
            System.out.println();
        }
    }
 
    public static void main(String args[]) {
        int queueSize = 5;
        String str = "D";
        ListQueue listQueue = new ListQueue(queueSize);    // 큐 생성
        
        listQueue.printListQueue();
        
        listQueue.enqueue("A");
        listQueue.printListQueue();
        listQueue.enqueue("B");
        listQueue.printListQueue();
        listQueue.enqueue("C");
        listQueue.printListQueue();
        listQueue.enqueue("D");
        listQueue.printListQueue();
        listQueue.enqueue("E");
        listQueue.printListQueue();
        listQueue.enqueue("F");
        listQueue.printListQueue();
        
        listQueue.dequeue();
        listQueue.printListQueue();
        listQueue.dequeue();
        listQueue.printListQueue();
        listQueue.peek();
        
        System.out.println(listQueue.searchNode(str).getData());
    }
    
}


//출처: https://freestrokes.tistory.com/86 [FREESTROKES' Develog]
```
# Priority Queue
: 우선순위가 높은 순서대로 출력
Max heap에서  
INSERT : complete binary tree맨 마지막 노드에 새로운 데이터가 추가 되고 Max heapify 
EXTRACT_MAX() : Max heap의 최대 값인 root값을 삭제하고 반환하고 Max heapify 해줌

class를 sorting하기 위해서
```
import java.util.PriorityQueue;
import java.util.Queue;

public class priority_queue_ex {
    public static void main(String[] args) {
        PriorityQueue<Integer> queue = new PriorityQueue<Integer>();//큐 생성
        queue.offer(5);//데이터를 집어 넣음
        queue.offer(1);//데이터를 집어 넣음
        queue.offer(2);//데이터를 집어 넣음
        print(queue);//큐를 MIN HEAP으로 SORT해서 출력
        System.out.println(String.format("poll: %d", queue.poll()));//poll
        System.out.println(String.format("poll: %d", queue.poll()));//poll
        System.out.println(String.format("peek: %d", queue.peek()));//poll
        System.out.println(queue);//poll
    }

    public static void print(Queue<Integer> queue) {
        System.out.print("data: ");
        queue.forEach((value)->{
            System.out.print(value);
        });
        System.out.println(String.format(" size: %d", queue.size()));
    }
}

```

```
import java.util.PriorityQueue;

public class priority_queue_ex2 {

    public static void main(String[] args) {
        PriorityQueue<Vehicle> pQueue = new PriorityQueue<Vehicle>();

        pQueue.offer(new Vehicle("대중교통", 70));
        pQueue.offer(new Vehicle("자가용", 45));
        pQueue.offer(new Vehicle("도보", 400));
        pQueue.offer(new Vehicle("자전거", 125));

        while(!pQueue.isEmpty()) {
            Vehicle v = pQueue.poll();
            System.out.println(v.getName() + " 시간 :" + v.getTime());
        }
    }

}
//class 만들기
class Vehicle implements Comparable<Vehicle>{
    private String name;
    private int time;

    public Vehicle(String name, int time) {
        this.name = name;
        this.time = time;
    }
    public String getName() {
        return this.name;
    }
    public int getTime() {
        return this.time;
    }

    @Override
    public int compareTo(Vehicle target) {
        // 자신의 값이 작으면 -1
        // 자신의 값과 같으면 0
        // 자신보다 값이 크면 1
        if(this.time < target.getTime()) return -1;
        else if(this.time > target.getTime()) return 1;
        return 0;
    }
}
```

# Double-Ended Queue
: Queue + Stack 의 구조 즉, 양쪽 끝에서 삽입 삭제 모두 가능 -> 스택 및 큐 로 사용가능
앞| offerFirst(앞에서 저장) pollFirst(앞에서 삭제)
뒤| offerLast(끝에서 저장) pollLast(끝에서 삭제)
> Deque<Integer> deque1 = new LinkedList<>();
> Deque<Integer> deque2 = new ArrayDeque<>();
* add(addLast) :rear 부분에 추가
* addFirst(push) : front 부분에 추가
* peek : front 값을 반환, 비어있음 null

```
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.LinkedList;

public class deque_ex {
    public static void main(String[] args) {
        Deque<Integer> deque1 =new ArrayDeque<>();
        Deque<Double> deque2 =new LinkedList<>();
    }
}

//출처: https://eskeptor.tistory.com/98 [Hello World]
```


