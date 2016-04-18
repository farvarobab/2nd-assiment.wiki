Welcome to the 2nd-assiment wiki!

anam razzaq roll no 50



public class Stack3 {
   private int top;
   int size;
   int[] stack ;

    public Stack3(int arraySize){
       size=arraySize;
       stack= new int[size];
       top=-1;
     }

    public void push(int value){
        if(top==size-1){
            System.out.println("Stack is full, can't push a value");
        }
        else{
            top=top+1;
            stack[top]=value;
           }
    }

    public void pop(){
        if(!isEmpty())
            top=top-1;
        else{
            System.out.println("Can't pop...stack is empty");
            }
    }

    public boolean isEmpty(){
        return top==-1;
    }

    public void display(){
        for(int i=0;i<=top;i++){
            System.out.print(stack[i]+ " ");
        }
        System.out.println();
   }
}
public Static void main(String[]args){

Stack3 s=new Stack3()
system.out.print(s.push(10));
}





