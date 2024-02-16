# Constructor Overloading
  
  * Whenever we have more than one constructor in our class then it is called Constructor Overloading.
  * In constructor overloading number of parameters or parameters should be different.

## Example : 

public class A {
	
	int a; double b; String c;
	A() // default constructor
	{
		a=100; b=45.35; c="samruddhi";
	}
	A(int x)  // parameterized constructor
	{
		a=x;
	}
	A(double y, String z)  // parameterized constructor
	{
		b=y; c=z;
	}
	
	public static void main(String[] args) {
		
		A r = new A();
		A r2 = new A(10);
		A r3 = new A(23.89 , "sayee" );
		System.out.println(r.a+" "+r.b+" "+r.c);
		System.out.println(r2.a);
		System.out.println(r3.b+" "+r3.c);
	}
}
### Output : 
100 45.35 sam

10

23.89 sayee

## Explanation : 
 
 - In the above example we can see there are three constructor in class A.
 - But each constructor has different nature. They contains different types of parameters.
 - In class A first we declare the instance variable int a,double b and String c.
 - After that we assign some values in default constructor.
 - To assign some values in parameterized constructor first we need to create object of those constructor. The values to be given in the parameterized 
   constructor will be assigned to the parameterized constructor object.
 - Any value found in int x ,double y and String z will be stored in instance variable int a , double b and string c.
 - Now we call the main method and run our program.
