[Project Proposal](https://github.com/jenna-shockley/CSC316-Skiplist/files/2376449/Project1Proposal.pdf)

Project 1: Airline Mileage Manager
Proposal







Jenna Shockley and Prem Subedi
CSC316: Data Structures for Computer Scientists
jnshockl@ncsu.edu 
pksubedi@ncsu.edu





North Carolina State University
Department of Computer Science

8/30/2017

Black Box Test Plan
We have three input text files called airline_info.txt, flight_info.txt, and cardholder_info.txt. The content of the text files is below.
airline_info.txt
DESCRIPTION,IATA_CODE,CALLSIGN,COUNTRY 
United Airlines,UA,UNITED,United States 
Delta Air Lines,DL,DELTA,United States 

flight_info.txt
YEAR,MONTH,DAY,DAY_OF_WEEK,AIRLINE,FLIGHT_NUMBER,ORIGIN_AIRPORT,DESTINATION_AIRPORT,SCHEDULED_DEPARTURE,DEPARTURE_TIME,DISTANCE,SCHEDULED_ARRIVAL,ARRIVAL_DELAY 
2015,12,20,7,UA,346,ORD,MIA,0730,0730,1197,1139,-20 2015,7,26,7,DL,1233,ATL,ORF,1030,1026,516,1209,-20 20

cardholder_info.txt
FIRST,LAST,DATE,FLIGHT,ORIGIN,DESTINATION James,Smith,12/20/2015,UA346,ORD,MIA 
Jane,Smith,12/20/2015,UA346,ORD,MIA
James,Smith,7/26/2015,DL1233,ATL,ORF 

To start the program, run MileageManagerUI.java.
Test ID
Description
Expected Results
Actual Results
testInvalidFile

(DT-trying to add an invalid file)
Preconditions:
MileageManagerUI.java has loaded successfully
The file nonexistent_file.txt does not exist
Steps:
Specify the file nonexistent_file.txt for the airline information input file.

The software prompts the user to enter three files: airline information, flight information, and cardholder information. The software reprompts the user to specify a new file.


testCardholderQuery

(ECP-finding data for name in file)
Preconditions:
MileageManagerUI.java has loaded successfully
The files airline_info.txt, flight_info.txt, and cardholder_info.txt exist and load successfully.
Steps:
Specify the files airline_info.txt, flight_info.txt, and cardholder_info.txt when prompted.
Choose to query cardholders to view detailed mileage information.
Enter the name James Smith.

It displays:
James Smith earned:
1197 miles with United Airlines (UA)
516 miles with Delta Airlines (DL)


testCardholerNoMiles


(BVA-search name not in files)
Preconditions:
MileageManagerUI.java has loaded successfully
The files airline_info.txt, flight_info.txt, and cardholder_info.txt exist and load successfully.
Steps:
Specify the files airline_info.txt, flight_info.txt, and cardholder_info.txt when prompted.
Choose to query cardholders to view detailed mileage information.
Enter the name Kristy Reed.

The system indicates that this user has earned no miles.


testProduceMileageReport
(ECP-producing the mileage report)
Preconditions:
MileageManagerUI.java has loaded successfully
The files airline_info.txt, flight_info.txt, and cardholder_info.txt exist and load successfully.
Steps:
Specify the files airline_info.txt, flight_info.txt, and cardholder_info.txt when prompted.
Choose to produce a mileage report for all cardholders.


It displays:
James Smith earned:
1197 miles with United Airlines (UA)
516 miles with Delta Airlines (DL)
Jane Smith earned: 1197 miles with United Airlines (UA)


testQuitAirlineMileageCalculator

(ECP-test quitting the system)


Preconditions:
MileageManagerUI.java has loaded successfully
The files airline_info.txt, flight_info.txt, and cardholder_info.txt exist and load successfully.
Steps:
Specify the files airline_info.txt, flight_info.txt, and cardholder_info.txt when prompted.
Select the option to quit the software.

The software closes, and the input files remain unedited.



Algorithm Design
In this section, you should provide pseudocode for the specified algorithm (see the project writeup).
Proposed algorithm
Make sure:
The algorithm contains all necessary pseudocode components to fully describe the algorithm
 Algorithm getMiles(flight, F)
          Input flight, the Flight object that stores the information for that particular flight.
                      F, an array of n number of flights.
        Output the miles traveled on the flight
set Flight variable match to lookUp for F with parameters of (F.)airline code and (F.)flight number
    return match
                                         

Algorithm lookUp(code, number)
    Input     code, the airline code
        number, the flight number
    Output the matching flight
    Initialize flightMatch to null
    Start at first position p at top of list
    While flightMatch is null
        if code(p) = code
if number(p) = number 
set flightmatch to flight at p
            else if number(p) < number
                scan forward in same list
            else
                drop down to the next list
        else if code(p) comes before code alphabetically
            scan forward in same list
        else
            drop down to the next list


                
            
        
     
    




                
                                     
            
                
                    
 
                
            
    
Data Structures
You must determine which data structure(s) would be the best choice for implementing an efficient solution to the problem. You must:
Describe the data structure(s) you will use.
Justify why you chose the data structure(s) in terms of runtime efficiency.
For each data structure you will use, describe the set of operations that you will need (for example: adding a value to the end of list, removing a node with a given value from a tree).
Describe at least one alternative data structure that could be used to solve the problem
Describe how the runtime efficiency of the alternative data structure(s) would compare to the one(s) you chose
We will be using following data structures for this project.
ListOfFlights: This will use a multi-key skip list. The linked list will be more efficient at runtime because it can add a new Flight object without having to create a new list. It will be ordered by multiple keys starting with increasing date first, then by alphabetized airline code, then by increasing flight number, next by alphabetized origin, and finally by alphabetized destination. The other operation we will need to use on this list is lookUp(). With the skip list implementation, the runtime for this operation will maximize efficiency. An alternative data structure would be an ordered array list. However, the add function for an array list would be slower than a linked list when adding objects into the middle of the array for sorting because the array list would have to resize by copying elements over into a new array. The array lists multi-key binary search efficiency for lookUp() would have a similar efficiency to that of the multi-key skip list implementation.
ListOfPassengers: This will use an ordered linked list, the exact same type of list as the ListOfFlights except with different keys.  It will be ordered alphabetically by last name and then by first name. We chose this over an ordered array list for the same reasons listed above.
ListOfAirlines: This will use an ordered linked list, the exact same type of list as the ListOfFlights except with different keys.  It will be ordered alphabetically by airline description. We chose this over an ordered array list for the same reasons listed above.
In this project we are required to add passengers, flights, and airlines to different lists. We are also required to look them up using their different characteristics(i.e. name, etc.).
So we will design our array based list to incorporate following operations.
add(...): Adds a passenger/flight/airline object into its ordered place.
lookUp(...) : Looks up a passenger, flight, or airline.

Operation
Skip List(Ordered Linked List)
Ordered Array List with binary search
add(...)
O(log(n))
O(n)
lookUp(...)
O(log(n))
O(log(n))

Algorithm Analysis
In this section, you should analyze the algorithm you designed earlier (see the project writeup) based on the data structures you selected.
Make sure:
An estimated running time T(n) is provided, and matches the algorithm
All work is shown for how the T(n) was calculated
The Big-Oh growth rate is provided and is correct
Work is shown to justify T(n) is O(f(n)), and is correct
In order to estimate the runtime for getMiles(flight, F), we first had to estimate the runtime for the lookUp() method it calls. The lookUp() method implements a multi-key skip list. For a single key skip list, the running time is estimated to be O(log(n)) based on the information in the powerpoint slides. However, our skip list uses 2 keys. Therefore, the skip list will have to access two keys every time it is comparing two objects. Accesing the first key will have a runtime of  O(1), and accessing the second key will have a runtime of O(1) also. Together accessing the two keys will cause the estimated run time to be T(n) = O(log(n)) + O(1).
The estimated runtime for getMiles(flight, F) is simply O(1) because there are only two lines of code.
Our total estimated run time for these algorithms would be T(n) = O(log(n)), where we will prove that O(log(n)) + O(1) is essentially still O(log(n)) using the limit test.
Show O(log(n) + 1) is O(log(n))
f(n) = log(n) + 1
g(n) = log(n)
Then using limit test, 
n f(n)/g(n) = {0, where f(n) is O(g(n)) but g(n) is not O(f(n))
                           {, where g(n) is O(f(n)) but f(n) is not O(g(n)).
                           {c, 0< c < , where f(n) is O(g(n)) and g(n) is O(f(n))

n (logn + 1) / (logn) = 1 + 0 = 1
Therefore, T(n) = O(logn)
Software Design
In this section, you must present your software design for implementing your proposed algorithm. You must provide a UML class diagram.
Make sure:
All UML notation is correct
All relationships required to implement the system are present
All classes demonstrate high cohesion
The full data structure(s) is/are included in the UML class diagram
The UML class diagram clearly demonstrates or follows a design pattern described by the student
Proposal:
In this project, we decided to use the model view controller design pattern. Using MVC allows for switching the UI from console based to GUI based without modification of the model classes. We started by creating the class MileageManagerUI, which would handle the user interface by interacting with the MileageManager class so that the user can request an action. The three IO classes--AirlineFileIO, FlightFileIO, and CardholderFileIO--perform the functionality of reading the input file that the user inputs on the GUI and creates the Lists for Airlines, Flights, and Passengers to the MileageManager when it is created. The MileageManager has three methods. The first method queryCardholders accepts first and last name of passenger as a parameter and finds a passenger from the passenger list, and then lists the miles he/she flew with each airline using the passenger’s flight list. The second method getMiles finds the total miles traveled in a single flight. The produceMileageReport calls the queryCardholders method for every passenger on the ListOfPassengers. The ListOfPassengers is made up of the Passenger object. Every Passenger has a ListOfFlights. However, due to the limited Flight information given in the Cardholder file, some of the Flight object variables will be null for every Passenger’s ListOfFlights. There also Airline objects and Flight objects, which each respectively make up the ListOfAirlines and the ListOfFlights.                               
UML diagram:        
        
