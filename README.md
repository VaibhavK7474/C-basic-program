# C-basic-program
This code is created on date 2/12/1025 here we get all basic program of C#


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello today we are staring C# project 2/12/24");
            Console.Write("Vaibhav ");
            Console.WriteLine("Kumbhar");

            String MyName = "King";
            Console.WriteLine(MyName);

            int Number;
            Number = 1;
            Console.WriteLine(Number);

            double dNumber = 74.99D;
            Console.WriteLine(dNumber);

            float fNumber = 8.5999999F;
            Console.WriteLine(fNumber);

            //Using "Const" keyword  for douse not change value 
            const int MyFixNumber = 1;
            // MyFixNumber = 5; // It will give  error

            int x = 5, y = 6, z = 9;
            Console.WriteLine(x+y+z);

            int p, l, m;
            p = l = m = 10;
            Console.WriteLine(p+l+m);

            //*Type Casting*
            //1 Implicity Casting
            int myInt = 10;
            double myDub = myInt; // Here we are coverting the data type from INT to Double (Small to Large)
            Console.WriteLine(myInt);
            Console.WriteLine(myDub);

            //2 Expicity Casting
            double dDouble = 9.75;
            int iInt = (int) dDouble;  // here we are converting data type from lARGE TO SMALL double to int
            Console.WriteLine(dDouble);
            Console.WriteLine(iInt);

            //Type Conversion Methods
            //It is also possible to convert data types explicitly by using built-in methods, such as Convert.ToBoolean, Convert.ToDouble,
            //Convert.ToString, Convert.ToInt32 (int) and Convert.ToInt64 (long):
            int myInt1 = 10;
            double myDouble2 = 5.25;
            bool myBool = true;

            Console.WriteLine(Convert.ToString(myInt1));    // convert int to string
            Console.WriteLine(Convert.ToDouble(myInt1));    // convert int to double
            Console.WriteLine(Convert.ToInt32(myDouble2));  // convert double to int
            Console.WriteLine(Convert.ToString(myBool));   // convert bool to string


            //User Input and Numbers
            //The Console.ReadLine() method returns a string
            //Therefore, you cannot get information from another data type, such as int.
            Console.WriteLine("Enter your age:");
            int age = Convert.ToInt32(Console.ReadLine());
            Console.WriteLine("Your age is: " + age);

            //*operator*
            //OR operator "||" 
            int Or = 5;
            Console.WriteLine(Or > 3 || Or < 4); //// returns True because one of the conditions are True (5 is greater than 3, but 5 is not less than 4)

            //And Operator "&&"
            int and = 5;
            Console.WriteLine(and > 3 && and < 10); // returns True because 5 is greater than 3 AND 5 is less than 10

            // Not Operator " ! "
            int Not = 5;
            Console.WriteLine(!(Not > 3 && Not < 10)); // returns False because ! (not) is used to reverse the result

            //*Math*
            //The Math.Max(x,y) method can be used to find the highest value of x and y:
            Console.WriteLine(Math.Max(5, 10));

            //The Math.Min(x,y) method can be used to find the lowest value of of x and y:
            Console.WriteLine(Math.Min(5, 10));

            //The Math.Sqrt(x) method returns the square root of x:
            Console.WriteLine(Math.Sqrt(64));

            //The Math.Abs(x) method returns the absolute (positive) value of x:
            Console.WriteLine(Math.Abs(-4.7));

            //Math.Round() rounds a number to the nearest whole number:
            Console.WriteLine(Math.Round(9.99));

            // *String Length*
            //the length of a string can be found with the "Length" property:
            string txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
            Console.WriteLine("The length of the txt string is: " + txt.Length);//The length of the txt string is: 26

            //ToUpper() and ToLower() Methods
            string tet = "Hello World";
            Console.WriteLine(tet.ToUpper());   // Outputs "HELLO WORLD"
            Console.WriteLine(tet.ToLower());   // Outputs "hello world"

            //string.Concat() method to concatenate two strings:
            string firstName = "John ";
            string lastName = "Doe";
            string name = string.Concat(firstName, lastName);
            Console.WriteLine(name); //-> John Doe

            //String Interpolation which substitutes values of variables into placeholders in a string.
            //Note that you do not have to worry about spaces, like with concatenation:
            // dollar sign ($) when using the string interpolation method.
            string firstName1 = "John";
            string lastName2 = "Doe";
            string name0 = $"My full name is: {firstName1} {lastName2}";
            Console.WriteLine(name0);

            // *Access Strings*
            //You can access the characters in a string by referring to its index number inside square brackets []
            string myString = "Hello";
            Console.WriteLine(myString[0]);  // Outputs "H"
            Console.WriteLine(myString[1]);  // Outputs "e"
            //You can also find the index position of a specific character in a string, by using the IndexOf() method:
            string myString1 = "Hello";
            Console.WriteLine(myString1.IndexOf("e"));  // Outputs "1"

            //Another useful method is Substring(), which extracts the characters from a string, starting from the specified character position/index, and returns a new string.
            //This method is often used together with IndexOf() to get the specific character position:
            // Full name
            string name1 = "John Doe";
            // Location of the letter D
            int charPos = name1.IndexOf("D");
            // Get last name
            string lastName3 = name1.Substring(charPos);
            // Print the result
            Console.WriteLine(lastName3); // ->Doe


            //Strings - Special Characters to print senteance in Duble cout "" we are use \"".... \""
            string txt1 = "We are the so-called \"Vikings\" from the north.";
            Console.WriteLine(txt1); //We are the so-called "Vikings" from the north.
            string txt2 = "It\'s alright.";
            Console.WriteLine(txt2); //It's alright.
            string txt3 = "The character \\ is called backslash.";
            Console.WriteLine(txt3); //The character \ is called backslash.

             //C# If ... Else
 /*Use "if" to specify a block of code to be executed, if a specified condition is true
 Use "else" to specify a block of code to be executed, if the same condition is false
 Use "else if" to specify a new condition to test, if the first condition is false
 Use switch to specify many alternative blocks of code to be executed*/

 //if Statement
 if (20 > 18)
 {
     Console.WriteLine("20 is greater than 18");
 }

 //else Statement
 int time = 20;
 if (time < 18)
 {
     Console.WriteLine("Good day.");
 }
 else
 {
     Console.WriteLine("Good evening.");
 }

 //else if Statement
 int time1 = 22;
 if (time1 < 10)
 {
     Console.WriteLine("Good morning.");
 }
 else if (time1 < 20)
 {
     Console.WriteLine("Good day.");
 }
 else
 {
     Console.WriteLine("Good evening.");
 }
 // Outputs "Good evening."

 //Short Hand If...Else     "variable = (condition) ? expressionTrue :  expressionFalse;"
 int time2 = 20;
 string result = (time2 < 18) ? "Good day." : "Good evening.";
 Console.WriteLine(result);

 // C# Switch Statements
 /*Use the switch statement to select one of many code blocks to be executed.
    The switch expression is evaluated once
    The value of the expression is compared with the values of each case
    If there is a match, the associated block of code is executed
    The break and default keywords will be described later in this chapter*/

 int day = 4;
 switch (day)
 {
     case 1:
         Console.WriteLine("Monday");
         break;
     case 2:
         Console.WriteLine("Tuesday");
         break;
     case 3:
         Console.WriteLine("Wednesday");
         break;
     case 4:
         Console.WriteLine("Thursday");
         break;
     case 5:
         Console.WriteLine("Friday");
         break;
     case 6:
         Console.WriteLine("Saturday");
         break;
     case 7:
         Console.WriteLine("Sunday");
         break;
     default:
         Console.WriteLine("There is no day ");  //The default keyword is optional and specifies some code to run if there is no case match:
         break;
 }// Outputs "Thursday" (day 4)


 //C# While Loop
 /*Loops can execute a block of code as long as a specified condition is reached.

 Loops are handy because they save time, reduce errors, and they make code more readable.
 The while loop loops through a block of code as long as a specified condition is True*/

 int i = 0;
 while (i < 5)
 {
     Console.WriteLine(i);
     i++;
 }

 //The Do/While Loop
 /*The do/while loop is a variant of the while loop. This loop will execute the code block once, before checking if the condition is true,
  * then it will repeat the loop as long as the condition is true.
  * The example below uses a do/while loop. The loop will always be executed at least once, even if the condition is false,
  * because the code block is executed before the condition is tested:*/
 int ii = 0;
 do
 {
     Console.WriteLine(i);
     ii++;
 }
 while (ii < 5);

 //C# For Loop
 //When you know exactly how many times you want to loop through a block of code, use the for loop instead of a while loop:
 for (int L = 0;  L < 5;  L++)
    //variable,condition,increases a value 
 {
     Console.WriteLine(L);
 }

 //Nested Loops
 //It is also possible to place a loop inside another loop. This is called a nested loop.
 //The "inner loop" will be executed one time for each iteration of the "outer loop":
 for (int O = 1; O <= 2; ++O)
 {
     Console.WriteLine("Outer: " + O);  // Executes 2 times

     // Inner loop
     for (int R = 1; R <= 3; R++)
     {
         Console.WriteLine(" Inner: " + R); // Executes 6 times (2 * 3)
     }
 }
 //The foreach Loop
 //There is also a foreach loop, which is used exclusively to loop through elements in an array(or other data sets):
 string[] cars = { "Volvo", "BMW", "Ford", "Mazda" };
 foreach (string V in cars)
       //(type variableName in arrayName)
 {
     Console.WriteLine(V);
 }

 //C# Continue
 //The continue statement breaks one iteration (in the loop),
 //if a specified condition occurs, and continues with the next iteration in the loop.
 for (int u = 0; i < 10; i++)
 {
     if (u == 4)
     {
         continue;
     }
     Console.WriteLine(u);//Out put will be 012356789
 }
        }
    }
}

