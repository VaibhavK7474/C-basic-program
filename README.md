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
        }
    }
}

