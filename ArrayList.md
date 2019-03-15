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