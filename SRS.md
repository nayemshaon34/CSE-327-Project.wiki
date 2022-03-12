Software Requirements Specification 
for 
“Tour Faster” Online Booking System  
Prepared by: 
  MD Nayem AL Kashem, ID: 1721070042 
Tamanna Jahan Tonny, ID: 1721640042 
                                            Farzana Haque, ID: 1821386042 
                                     Sadman Mahmud Shipu, ID: 1722313642 
 
North South University 
Software Engineering (CSE327) 
Section - 06 
6th March, 2022 # # 



Contents 
Revision History ............................................................................................................................................. 1 
1 Introduction ................................................................................................................................................. 2 
1.1 Purpose ................................................................................................................................................... 2 
1.2 Intended Audience.................................................................................................................................. 2 
1.3 Intended Use ........................................................................................................................................... 2 
1.4 Product Scope ......................................................................................................................................... 3 
1.5 Risk Definition ....................................................................................................................................... 4 
2 Overall Description ..................................................................................................................................... 5 
2.1 User Classes and Characteristics ............................................................................................................ 5 
2.2 User Needs ............................................................................................................................................. 5 
2.3 Operating Environment .......................................................................................................................... 5 
2.4 Constraints .............................................................................................................................................. 6 
2.5 Assumptions ........................................................................................................................................... 6 
3 Requirements ............................................................................................................................................... 7 
3.1 Functional Requirements........................................................................................................................ 7 
3.2 Non Functional Requirements ................................................................................................................ 9 
Appendices .................................................................................................................................................... 10 
A Glossary ...................................................................................................................................................... 11 





1 
Revision History 
Revision Date Author(s) Description 
1.0    
2.0    
3.0    
4.0    



2
Chapter 1
Introduction
In this monotonous and fast-growing life, we all are leading busy lives. Being robots basically, we all are human and
we need fresh air and must attach to nature.
Dr. Tamara McClintock Greenberg, a San Francisco-based clinical psychologist and author of Psychodynamic
Perspectives on Aging and Illness says, "The stress of work and daily demands can distract us from what we find to be
meaningful and interesting,"
Patrick Rothfuss said, “If you want to know the truth of who you are, walk until not a person knows your name. Travel
is the great leveler, the great teacher, bitter as medicine, crueler than mirror-glass. A long stretch of road will teach you
more about yourself than a hundred years of quiet introspection.”
Allan Hinton, a London-based photographer who quit his job to become a full-time traveler tells “One of the worst
experiences I had, early on in my travel life, was being mugged of loads of cash and my passport just a day before I was
due to fly home. It taught me to accept situations like this more calmly and to attach less emotion to belongings. Now,
I can get over similar stressful situations very quickly, without having the issue get me down for long,”
So, we all can be clear now what a tour can do to our daily life. In our country, we have so many places to visit and
have the opportunity to connect our soul to nature. We can look out of the country also because there are so many places
full of wonder. But due to a lack of information and ideas, we can't wrap up ourselves to dip into our nature. So by being
with friends, family or solo we can give a tour to different places of our country. or we can make a group of our people
who all are interested to sip a natural quick refreshment. So the solution for this we make a tour based application which
name is "Tour faster".
1.1 Purpose
To create a web application "Tour faster" which helps people to find a piece of good tour information. People can find
different places to give a tour with all information like costs, where to stay and which surroundings should be watched.
They can easily find a good deal for a weekend with no hassle. They can also review the trip so there will be public
availability so the chances for good service are top-notch. They can make groups of people to join with them. So, our
motto can be said like "life should be adventurous".
1.2 Intended Audience
• Developers
• Project Testers
• Marketing Department
1.3 Intended Use
• Developers:
Developers can use this SRS to easily understand what’s the project about, which part they should focus




3
Chapter 1: Introduction
more, which part to improve, find if there is any scope to add new features or function for any upgrade.
• Project Testers:
Testers can use this SRS to test the application as per requirements. This will make the testing more organised as
from SRS, testers can easily get the idea where to look and what errors/ bugs hey should be looking for.
• Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote and what are the
features of this project and how this features will help the clients or users.
1.4 Product Scope
Basically this web based application is for Traveller. This application will contain some features and will ease up the
sufferings of the traveller. Because this will help traveller to get affordable and comfortable journey:
• User can book or cancel packages.
• User can know the price of different packages.
• User can know the facility of different packages.
• User can view and choose the destination.
• User can search for packages details.
• Users can get authority’s phone numbers to make calls.
• Tourism authorities can also use this application to update their information and services.
Objective of our web application is to:
• Give online platform to the traveller to book package..
• Give online service to the traveller to choose the destination from home.
Goal:
• Our Goal is to provide easy access and solution for travellers.
• We are providing online service so that user can take instant decision about tour.
• This system connects customers and agents directly, provides a feedback mechanism for tourists, maintains and
controls the database of tourists' information, and gives a variety of travel services.
• User can take travel tips from online that would save their time




Chapter 1: Introduction 4
1.5 Risk Definition
1. Too many server request is not controllable for the server.
2. Too much user at a same time can cause server traffic.
3. Internet issues can create problem while visiting the website.
4. All the tourist might not have a smartphone or a computer to get access into the web page




5
Chapter 2
Overall Description
We are going to build a web based application that will provide tour management system (tour faster) to the user. We
will use React, CSS3, HTML5, Bootstrap to create the project. We will add some features to the project. Features are
React, React Hooks, React Context, Mobile friendly layout (responsive), React Router Stylish, clean, responsive layout,
Authentication and Dynamic Route. This project is to maintain some pages. The pages are Home, About, Contact,
Services, Log In, Register, Manage All Orders, My Order and Tours. This platform will have both service recipients
and service provider. This system will provide some functionality to facilitate the tours information. It will show all the
information about the tour.
2.1 User Classes and Characteristics
This management system application will provide a very useful and necessary services to the user for information related
to the tour.
• User can be anyone.
• User can be a service provider.
• User can be emergency help service provider.
• User should understand English.
• User can be anyone interested in viewing the contents of the website
2.2 User Needs
Here people can find make a budget-friendly tour, basically according to their choices they can make plans. Abroad
tour lovers can use this application comfortably because sometimes they can't make a tour plan abroad due to lack of
information, there they can use it smoothly for making their best tour plan.
Sometimes solo travelers who want groups for the long tour here can easily form a group, So, they can easily make a
plan with other groups. Best consultancy availability, in about us they can get various social links by which they easily
contact with the owner and can view location and videos on social media. basically in a whole of details information.
Viewers of the website can view the current prices, information, articles, and other contents of the website.
2.3 Operating Environment
Operating Environment for Tour Faster is listed below:
• Operating System: Any Operating System (Windows, Mac, Linux, etc) which supports browsing.
• Database: Mongo DB.
• Front-End Interface: HTML, CSS3, Bootstrap 5, React.
• Back-End Platform: JavaScript, Node JS, Express Js, Heroku



6
2.4 Constraints
• JavaScript has been used as the Programming Language to Develop this website.
• The developed system must be compatible with the client's operating system, which is Windows.
• The website has to be completed and deployed within 2 months.
2.5 Assumptions
• Users can read and write either English.
• Users have devices that support internet service.
• Users can browse for tourist spot.
• Users have good internet connection.
• Users are familiar with web browsing and can interact with the website



7
Chapter 3
Requirements
3.1 Functional Requirements
1. As a New User,
want to register with all the information needed so that, the system can create my account and remember me
and my data.
Confirmation
• User will put his Full Name, Email ID, Password.
• User has to create a password and reconfirm it.
• If two passwords are different then it will show an error text to the user.
• If any of the text fields left blank then it will show an error.
• User will be asked to enter an email and if there is an already existing email registered in database.
2. As a User,
want to log in with my username and password so that, I can get access into the system.
Confirmation
• Users will get access to the features that their account allow them.
• If the user doesn’t have an account yet then he has to register first.
• If the user enters a wrong username or password then they will get an error text.
• If the user enters a wrong password, then the log-in page will appear again with the filled username
and password text field.
• If the user forgets his password, then he has to click the "Forgot Password?" option to recover that.
• System will note down the Signup date.
3. As a user,
I would like to get a Tours So that, I see the top rated tours and top regular tours. It will show all information
about the tour.
Confirmation
• User will see the top rated tours and top regular tours. It will show all information about the tour.
• Users will able to book tours.
• To book a tour, users need to register with their name, mail, address, city and phone number.
• User needs to select the available tour place.
4. As a user,
I would like to get an Add New Services. With the add new service we will be able to add new tour places.




8
Confirmation
• Service Provider add a new tour service.
• Service Provider will add tour name, total cost, short description, description title, tour description,
stay time, location, departure time, return time for service.
• To Service Provider will add what will be included in the tour and what will not be included.
• If Service Provider will add some thumbnail image, cover image, gallery images of each place to
increase user attraction.
5. As a user,
can book his desire package and see the details of that package. so that user can book the package cautiously.
Confirmation
• Users can see their desired products with proper details.
• Users will be able to observe the departure time, return time.
• Users will be able to see the information of the offered packages and the included offers.
• Users can view the photos of the specific tourist spot in a gallery section where he/she ought to visit.
• To book a package, Users will have to write their Full Name, Address, City, Phone Number.
6. As a user
In my order sections, User can manage their orders. They can modify their bookings without any hassles.
Confirmation
• Users has access to modify the orders
• Users can view their bookings.
• Users can cancel their bookings.
• Users can again make their new bookings according to their choices.
7. As a user,
I want to know more about the application and its system and want to connect or communicate with consultants
whenever it is needed.
Confirmation
• Users can know for which purposes the system is used.
• In the contact section users can send messages through email.
• Users can get connected through social platforms.
• Users can communicate through the system hotline.
8. I want to search available packages, hotel, tourist spot & their prices so that, I can get info about these.
Confirmation
• User have to put the name of packages, hotel & tourist spot.
• User can view the details about tourist place.
• User can book available packages, hotel & tourist spot.
• Users will be able to see the prices of different offers



9
9. As a toursim authority,
I want to provide update of packages, hotel list, travelling place so that, travellers can get information
about update.
Confirmation
• Tourism authority will update their available packages and hotel list.
• Tourism authority will update their prices & travelling spot.
• Tourism authority will have all the records of travellers & their stuff.
3.2 Non Functional Requirements
Performance Requirements:
• This system should work very fast and it must have better design to get better performance at peak time.
• Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.
Security Requirements:
• System must have secure database.
• Only Normal user will read or wirte information but only the admin will have power to modify information.
System Availability:
• The system should be available at all time 24/7 hours a day without any interruption.
Error Handling:
• The operating system must handle expected or unexpected errors in such a way as to avoid loss of information
and long down time period.
Safety Requirements
• Our system must ensure the data security as it contains the customer's personal information.
• The system model must not be harmful for the users



0
Appendices





1
Appendix A
Glossary
Passport: A passport is an official travel document issued by a government that contains a given person's identity. It
enables its holder to travel to and from foreign countries and to access consular assistance while overseas. The document
certifies the personal identity and nationality of its holder. Standard passports contain the full name, photograph, place,
date of birth, signature, and expiration date of the passport. While passports are typically issued by national governments,
certain subnational governments are authorized to issue passports to citizens residing within their borders.
NID: The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon
turning 18 years of age. The NID is a government-issued photo ID just like the Bangladeshi Driver’s license, which is
also a biometric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple
essential public services in the country, such as obtaining utility connections, as well as private services, such as opening
bank accounts.
SRS: SRS Stands for Software Requirements Specification. It is a description of a software system to be developed.
The software requirements specification introduces the Project, gives an overall description of it, and lays out functional
and non-functional requirements of the Project. It may include a set of use cases that describe user interactions that the
software must provide to the user for perfect interaction and the perfect solution. This SRS will be used by the current
and future Developer team and the maintenance team