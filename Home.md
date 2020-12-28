# Coding Conventions to be followed 💯 
* Any **local variable** used should be **started with underscore**.
```int _health; int _myAge;```
 **They should follow camel case.**

***

* **Class name, function name** should be in **Pascal Case. First letter capitalized of every word**. Ex. `public class FirstProject.  public int GetHealth()`

***

* If there is an “ **if / while** “ condition try to make a **bool variable for the inside conditions**.
```C++
 int _age = 18,  _drivingExperience = 5;
	       if( _age >= 18 && _drivingExperience > 5)
		cout<< “Can Drive”<<endl;
```
This can be written as 
``` C++
bool _canDrive = _age >= 18 && _drivingExperience > 5 ;
                        if ( _canDrive )
		   cout <<” Can Drive “<<endl;
```

***

* **Proper indentation** should be followed.
