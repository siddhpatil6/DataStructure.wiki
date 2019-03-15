# ArrayList
Java ArrayList class uses a dynamic array for storing the elements. It inherits the AbstractList class and implements List interface.

### The important points about Java ArrayList class are:

* Java ArrayList class can contain duplicate elements.
* Java ArrayList class maintains insertion order.
* Java ArrayList class is non synchronized.
* Java ArrayList allows random access because array works at the index basis.
* <b> (Imp)</b> In Java ArrayList class, manipulation is slow because of a lot of shifting needs to occur if any element is removed from the array list.

## Program - 
```
class ArrayListz{  
 public static void main(String args[]){  
  ArrayList<String> list=new ArrayList<String>();//Creating arraylist  
  list.add("Ravi");//Adding object in arraylist  
  list.add("Vijay");  
  list.add("Ravi");  
  list.add("Ajay");  

  //Traversing list through Iterator  
  Iterator itr=list.iterator();  
  while(itr.hasNext())
  {  
   System.out.println(itr.next());  
  }  
  
   //Traversing list through for-each loop 
   for(String obj:list)  
   {
    System.out.println(obj);  
   }  
 }  
}  
```
## Peroformance 👍 
### Big' O' values for our ArrayList functions are:
* Get O(1)		
* Add O(1)	
* remove O(1)

## Interview Questions -
### How to synchronize Array List in Java?
By Default ArrayList is not synchronized, but it is possible to create a synchronized arrayList by following two ways
* Using Collections.synchronizedList() method
* Using thread-safe variant of ArrayList which is : CopyOnWriteArrayList
In real interview there is a 100% chance the next question they will ask is

### What is CopyOnWriteArrayList ?

CopyOnWriteArrayList: is a concurrent Collection class and it implements List interface like ArrayList, Vector and LinkedList.

But it is a thread-safe collection and it achieves its thread-safety in a slightly different way than Vector.

As name suggest CopyOnWriteArrayList creates copy of underlying ArrayList with every mutation operation e.g. add or set.

Normally CopyOnWriteArrayList is very expensive because it involves costly Array copy with every writes operation.

But its very efficient if you have a List where Iteration outnumbers mutation e.g. you mostly need to iterate the ArrayList and don't modify it too often.

Iterator of CopyOnWriteArrayList is fail-safe and doesn't throw ConcurrentModificationException even if underlying CopyOnWriteArrayList is modified.

Once Iteration begins because Iterator is operating on a separate copy of ArrayList. Consequently, all the updates made on CopyOnWriteArrayList is not available to Iterator.

 
### How to get sublist from ArrayList in Java?
Answer: We can get a list of elements by using subList() method. This would be very helpful in case of a sorted list.    


###: How do you increase the current capacity of an ArrayList?
The capacity of an ArrayList is automatically increased when we try to add more elements than the current capacity. However, to manually increase the current capacity, the ensureCapacity() method is used.    
Question: What is the difference between length() of array and size() of ArrayList methods?
If we call length() method on the array, it will return how many elements. We can store in this array, this is known as capacity, but if we call size() function of ArrayList class then

It will return a total number of elements currently stored in ArrayList, which is always less than or equal to capacity.

 
### What is CopyOnWriteArrayList in Java?
It's a concurrent collection class which is introduced as an alternative of synchronized List in Java. This class take advantage of advanced thread-safety technique instead of locking. It's very efficient if ArrayList is mostly used for reading purpose. Because it allows multiple threads to read data without locking, which was not possible with synchronized ArrayList. See answer to learn more about CopyOnWriteArrayList class.

```
public class MainClass
{
public static void main(String[] args)
{
ArrayList list = new ArrayList();

//Now 'list' can hold 10 elements (Default Initial Capacity)

list.ensureCapacity(20);

//Now 'list' can hold 20 elements.
}
```

### While passing an ArrayList to a method or returning an ArrayList from a method, when is it considered to be a security violation? How to fix this problem?

When one passes the array to a method, if array is assigned to the member variable directly without making a copy of it. It could lead to a scenario that the original array when changed by the caller will also end up changing the array passed to the method.   
 
### When would you use ArrayList and when LinkedList?
ArrayList works best for cases where you're doing random access on the list and a LinkedList works better if you're doing a lot of editing in the middle of the list.

for a complete overview check the answer to performance and ArrayList VS Linked list questions below on the page.

 
### What is the time complexity of different ArrayList operations in terms of big o notation?
 
Operation	
Get O(1)	
FAST:Since ArrayList uses array as underline data structure and array is index based data structure searching in array using array.get(index) will take O(1)
Add O(n)	
SLOW:Add operations is slow consider the case if underlying Array is full, we need to copy contents to new array which makes inserting an element into ArrayList of O(n) in worst case, while ArrayList also needs to update its index if you insert something anywhere except at the end of array
Contains O(n)	
SLOW: Same reason as above, we need to iterate all the values in order to find the one we are looking for . But it will be 0(1) if the value we are looking for is the first value in the arrayList
Remove	 O(n)	SLOW: Again we need to iterate the whole arrayList to find the value we want to remove.
 
Question: Are arrayLists thread safe ?If not then how can we make it thread safe?
ArrayList are non- synchronized and therefore are not suited for multithreading environments.

But There are two ways to synchronize an ArrayList explicitly:

Using Collections.synchronizedList() method
Using thread-safe variant of ArrayList: CopyOnWriteArrayList