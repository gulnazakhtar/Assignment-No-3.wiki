/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package javaapplication3.newpackage;

/*
 Gulnaz
 */



public interface NewInterface {
    int salary = 1000;
    
    public int addNumber (int a, int b);
    
    
}





/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package javaapplication3.1.2;

import javaapplication3.1.NewInterface;




public class showData implements NewInterface 
{


    @Override
    public int addNumber(int a, int b)
    {
        int c;
        c = a+ b;
        return c;
    }
    
    public static void main (String args[])
    {
        showData ob = new showData();

        System.out.println(ob.addNumber(3, 17));
        System.out.println(salary);
    }
}


Q#2: variable exist in java interface or not?

Ans: Variables exist in interface Variables declared in interface are public, static and final by default. interface Try { int a=10; public int a=10; public static final int a=10; final int a=10; static int a=0; } All of the above statements are identical. Interface variables must be initialized at the time of declaration otherwise compiler will through an error. interface Try { int x;//Compile-time error }

Q#2&3:Importing methods in the Java library and the use of built in library functions.

The Standard Java library consists of a number of packages Each package consists of a number of classes (that provide similar functionality)

o The classes are organized into packages according to the functionality of the methods in a class. o In other words: A package contains classes with methods that solve a related problem.

• The standard Java library is named java • A package named xxx inside the standard Java library is named java.xxx

Some commonly used packages:

java.lang: Provides classes that are fundamental to the design of the Java programming language.

java.util: Contains the collections framework, legacy collection classes, event model, date and time facilities, internationalization, and miscellaneous utility classes (a string tokenizer, a random-number generator, and a bit array).

Making programs (methods) in Java's standard library more accessible: importing a class:

Rule of usage: o If you want to make a class inside the Java library accessible without using the class path, a Java program must first import the class (with an import clause)

Syntax to import a class from the Java library: import classPathName ;
Examples: import java.lang.Math; public class MyProgram { public static void main(String[] args) { double a;

     a = Math.sqrt(2.0);    // Save computed value in variable

 System.out.println(a); // You can print the saved value later   
  }
}

Q#4:Error in the first Question?

Ans: Missing @override before describing the Methods also missing import class.
