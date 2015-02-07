Please feel free to add anything you think is missing!

###Class Names

Use *CamelBack*
* Line
* AudioSystem

###Variable Names
Use *camelBack*, starting with lowercase
* Line **line;**
* AudioSystem **myAudioSystem;**

###Private Member Variables
Use _camelBack, starting with underscore and lowercase
* _myMap;
* _myCamera;

###Generic Variable names
Generic variable names should have the same name as their type
* void setInstance(Instance instance);
* void Connect(Database database);

###Method Names
Use camelBack, starting with lowercase. Also, name should contain a verb describing functionality.
* **get**Name();
* **calculate**Distance();
* **zoom**Camera();

###Abbreviations
UsecCamelBack, starting with lowercase.
* export**Html**Source();
* open**Dvd**Manager();

###Some Name Conventions

* Avoid using object name in member method name
    * line.getLineLength() -> Not good
    * line.getLength() -> good

* *get/set* must be used where attribute is accessed directly
    * employee.getName();
    * employee.setName(name);

* *is* prefix should be used for boolean variables/methods
    * boolean isOpen();
    * boolean isVisible();
    * *has* and *can* also legit
          * hasLicense();
          * canEvaluate();

* Plural form on collections!
    * Collection<Point> points;
    * int[] values;

* Use *n* when dealing with numbers of object
    * int nLines;
    * int nPoints;

* Use *i,j,k* for iterator variables


