Summary of the project 
 By Nitzan 203826813 and Rivka 208736827 
In this project we implemented and represent monom and polynom as list of monoms. The Monom is represent in the shape of ax^b where a is real number and b is an integer (none negative). 
The polynom is represent as list of monoms in the shape of a_1x^b_1+a_2x^b_2+…+a_nx^b_n (x can be capital latter or lower-case latter, can use space between +/- and the power can’t be negative). The polynom has a number of functionalities such as add another polynom or monom, subtract polynom, derivative of the polynom, find the root in a range of x0 and x1, and more. 
1. Class Monom: 
This class represents a simple Monom of shape ax^b. where a is a real number and b is an integer (not negative). 
This class has 2 fields, 2 constructors and 7 methods. 
Fields: 
* double _coefficient – the coefficient of the Monom. 
* int _power – the power of the Monom. 
Constructors: 
* Monom(double a, int b) – creates new Monom where a is the coefficient and b is the power. 
* Monom(Monom ot) – copy constructor creates new Monom with same coefficient and power as the Monom ot. 
Methods: 
* Void add(Monom m) – add the Monom m to current Monom. 
* Monom derivative() – derivative Monom and return new Monom. 
* double f(x) – return the result of f(x) in Monom. 
* double get_coefficient() – return the coefficient Monom. 
* int get_power() – return the power of Monom. 
* String toString() – return String a representation of this Monom in the shape ax^b
* monom darivative – return the dairvative of Monom 
2. Class Polynom
This class represents a Polynom of shape multiple Monoms: a_1x^b_1+a_2x^b_2+…+a_nx^b_n. 
This class has the functionality to add, subtract, multiply Polynoms and more. 
This class has 1 field, 3 constructors and 19 methods. 
Fields: 
* ArrayList<Monom> arrayListPolynom – an arraylist of Monoms to represent the polynom. 
Constructors: 
* Polynom() – creates new Polynom where ArrayList is initialize to be empty 
* Polynom(String str) – creates new Polynom from a given string after he convert the string into Monoms and add it to the * arraylist. It checks if given wrong input such as empty string, negative power or illegal string. At the end it removes * coefficient with 0 and sort the arraylist from higher to lower power. 
* Polynom(Polynom_able p1) - copy constructor creates new Polynom with the same Monoms as the Polynom p1. 
Methods: 
* void sort() – a private method that sort the arrayList from higher power to lower. 
* int size() – a private method return the size of ArrayList 
* void removeZero() – a private method remove all the Monoms with the coefficient 0. 
* void add(Monom m1) – add to the Polynom a given Monom m1 using the add method from Monom class. If the Polynom has Monom with same power as m1 to this Monom else it add a new Monom to the Polynom. At the end it removes coefficient with 0 and sort the arraylist from higher to lower power. 
* void add(Polynom_able p1) – add to current Polynom the give Polynom p1. This method using the add of this class. At the end it removes coefficient with 0 and sort the arraylist from higher to lower power. 
* double f(x) – return the result of f(x) of Polynom using the Monom function. 
* void substract(Polynom_able p1) – substract current Polynom with given Polynom p1. This method creates new Polynom that has same Monoms but has the opposite coefficient and then using the method add of this class. 
* void Multiply(Polynom_able p1) – multiply current Polynom with given Polynom p1. 
At the end it removes coefficient with 0 and sort the arraylist from higher to lower power. 
* boolean equals(Polynom_able p1) – check if this Polynom equal to p1. Check each Monom to see if they are equals. 
* polynom_able derivative() – return the derivative of this Polynom. 
* Boolean isZero() – check if this Polynom is zero Polynom. Return true if arraylist is null or equal to 0. 
* Polynom_able copy() – return new Polynom equals to this Polynom (has the same Monoms). 
* double root(double x0, double x1, double eps) – find the root in the between x0 and x1 where x0 is starting point and x1 is end point and eps is step (positive) value. 
* double area(double x0, double x1, double eps) – compute Riemman’s Integral over this Polynom starting from x0 till x1 using eps size of rectangle. Return the approximated area under x-asis below this Polynom and between [x0,x1] range. 
* double areaUnderX(double x0, double x1, double eps) – compute Riemman’s Integral over this Polynom starting from x0 till x1 using eps size of rectangle. Return the approximated area above x-asis below this Polynom and between [x0,x1] range
* Iterator<Monom> iteretor() – return an Iterator of Monoms over this Polynom(has the method hasNext(), next() and remove()). 
* String toString() - return String a representation of this Polynom in the shape a_1x^b_1+…+a_nx^b_n. 
* Void runGUi()-Create graphical contact of the polynomial with GUI
* void run GUI(doubla x0 , double x1)- A function that accepts 2 x values ​​to be used as a range for the polynomial we describe graphically
We have used a grid tool for drawing polynomials https://github.com/JiangTianXiang/Grade-12-Calculus-Graphing-Calculator.
 A network package that displays graphical drawing of a polynomial in a given field. Besides, it shows the local extreme points and extremes at the edges by displaying the extreme points in a different color.
In the graph you can see:
* The polynomial function
* Derivative function
* The area within the given range on the X axis and under the X axis
* Function range on the X axis
* The range of the function on the y axis
https://github.com/JiangTianXiang/Grade-12-Calculus-Graphing-Calculator/blob/master/ScreenShot/All%20functions.JPG
3. Class Monom_Comparator: 
This class compare the power of 2 Monoms. 
This class has only 1 method. 
Methods: 
* int Compare(Monom arg0, Monom arg1) – compare the power of 2 Monoms. If the power equal it returns 0, else if the power of Monom arg1 is higher it return positive else it returns negative power if Monom arg0 is higher. 
4. Class Test: 
* This class test the project and has 1 method. 
Methods: 
* void test1 – test of all methods in the project 