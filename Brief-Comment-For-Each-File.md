Here is a comprehensive brief description for every file within our application.
This is done in order that the files appear within the project itself.
Please ignore asterix/dots. Consider the entire block below the header (of the file name) to be one single entity all related to that header.

## ChangeList: 
 * What is life without change?
 * I don't know, I am not a philosopher. Please don't ask me. Please... :(
 *
 * So in our application we make use of a lot of models, viewers and controllers (MVC is great!)
 * and so we need to have some way of informing all of these various parts about just WHAT on
 * Earth is going on in the rest of the application!
 *
 * (or Mars, if this application ever gets to Mars-- ooh or I might set my sights higher
 * and hope for Pluto or mayb- *cough cough*)
 *
 * So we create, in very common MVC fashion, a big beautiful w-...list.... of notifications. This
 * list is going to be populated with a large number of Notification objects that are described
 * in the notification class (Please don't make me type more, mercy!).
 *
 * When something changes in the application, who are you gonna call? (No, not ghostbusters)
 * The ChangeList!
 *
 * So we give the application to populate this big beautiful list of notifications with a ton
 * of different notifications that are tied to various parts of the application. Sounds awesome
 * right?! Well it gets even better! When the notification list is fully populated we are going
 * to let the user actually have a method that lets them push ALL of this to a particular user's
 * database! Now that is glorious, and majestic.



## EditSkillActivity:
 * Our application is based off of the notion of facilitating the entire process of one user
 * being able to offer another user a skill. They make a trade from one user to another user
 * through our application.
 *
 * That being said, how possibly could the ability to edit a skill (THE thing offered during trades)
 * not be one of our core functionalities?!
 *
 * This class will be all about editing the skills that users offer, storing relevant values into
 * a swath of attributes and then giving other classes the methods to interact with this!
 *
 * ~~ACCESS:
 * This class is a public class, meaning that any other part of the application (class, etc) has
 * complete access to this class and it's functions once it is instantiated into an object. For
 * the ability to edit skills, this allows the ability to actually edit skills to be pervasive
 * throughout our entire application. Meaning that this is not locked down to one single class.
 * Flexibility is critical.
 *
 * However this is likely a large misnomer of the word "class" , as this is actually an activity
 * (more UI related) as well as utilizing the android framework to make all of our classes
 * come to life.


## EditTradeActivity:
 * Since trading is THE major selling point of this application it would only make sense for
 * us to actually be able to modify the trades that we are actually using in this application.
 * Trades are their own object (Please go to that class in order to see all of the details and
 * the description of what the class does and it's methods!). Since trades are their own
 * object it makes life a great deal easier to deal with when we actually have a place within
 * the application where we can actually let the android framework (android studio) manage
 * what the user is going to actually do with the application to interact with this object.
 *
 * How else are we going to have the user interact with it? "Tada here is a class, we hope you
 * somehow figure out a way to interact with it!" Buttons, UI, layouts... this is all essential
 * for any sort of decent user experience. Without it we are in trouble! Big... big trouble!

## Elastic: 
 * Suppose we have an application where it is useful for us to transfer data between users.
 * Suppose we want this data to also be maintained indefinately even if every user in the world
 * turned off their devices and / or deleted their application.
 *
 * How do we achieve persistence, transfer of information, etc?
 * Databases.
 * In our application we're making use of the database type that is called ElasticSearch and
 * this is going to be very different from SQL. In this instance we're going to have a mostly
 * web-browser based database type that interacts with the application to store and maintain
 * and allow modifications to the data of our various users. JSON objects, GSON objects are
 * going to be the primary way that we're going to interact with this application.
 *
 * This likely is going to be quite a daunting experience for people new to elastic search
 * (Like us. Ow. The pain.) so I will go into detail here and explain what every step along
 * the path of this application is actually doing in this class right here and right now.
 

## FriendsList:
 * In an application that is based upon users trading skills with other users... does it not
 * make complete sense to have some sort of list that is assocaited with all of the users
 * that this user is correlated with? This is what this FriendsList class is all about! Put
 * users together into friendship groups! Lovely!
 *
 * This is going to maintain a few attributes such as the current identifier for the current user
 * who actually "owns" this friendslist. This is what will actually associate the user to the
 * object.
 *
 * Then we have three attributes lists that are going to relate the user in question to
 * a list of friends, then a list of old friends and then a list of new friends. We're going to
 * then hand the methods that are going to allow the classes of the remove, add, get, check if
 * the user has, a friend. And then another method that is going to actually allow the user
 * to commit all of their changes to their friendslists to the database.
 

## GetResponse:
 * Elastic returns a bunch of meta data along with the actual data we want. This is a wrapper
 * around meta data that allows returns in responses.
 *
 * This is going to be correlated with the elastic class that we use (please read up more on
 * elastic for that respective class). In this instance we are basically using this to
 * butcher out the data that we want when we retrieve data from elastic search database.
 *
 * Meta data is evil. ALL ATTRIBUTES LISTED HERE

## HalfTrade:
 * We're going to have half a trade involved in this class. Our application is completely
 * dedicated around various users trading their skills to one another, similarily to the trade
 * class we're going to have this class focus ESPECIALLY on each half of the trade that is going
 * on at any given point of time!

## ID:
 * BEFORE I EVEN BEGIN: This is a GENERAL ID THAT IS USED FOR
 * 1: USERS
 * 2: TRADES
 * 3: INVENTORIES
 *
 * This is used for ALL THREE. However in the description below I will use specific examples at
 * times. BUT DO NOT GET CONFUSED. THIS ID IS A GENERAL ID THAT COVERS ALL THREE OF THESE.
 *
 * An ID is going to be the absolutely essential core bit of information that this application
 * is going to utilize to identify the user to other users, trades, and inventories This is going
 * to be how the user, trade or inventory is going to be shown and will tie the user down to a
 * particular string of characters. That being said this is a core feature that is weaved through
 * the entire application making touches/references to multiple classes across multiple files.
 * This is the quissential identifier.
 *
 * In this object we have the private number that is going to be associated with the user and this
 * is going to be the arbitrarily assigned id of the user. This is not something that we exactly
 * want the user to care about, this is something that the application is going to care about.
 
## Image:
 * So our program is core on trades, and profiles and users. Users have profiles and there is a
 * very clear way to make their profiles and their offers (of skills) more lucrative, exciting,
 * cool and overall appleaing...
 *
 * Colorful images! We're going to actually grant the user the ability to actually go through
 * their application and select an image (or upload a new one!) where they will be making an
 * image class.

## InactiveTradeException:
 * In this application we can have many sorts of exceptions,
 * it is our goal to handle these exceptions in the best way possible. And so we personally
 * went out of our own ways to make a specific exception for inactive trades!
 * This will act as a generalized exception for now and allows us the ability to personalize
 * our particular ways of tackling the problems of an inactive trade! :)
 

## Inventory:
 * This is going to be the class where we have the inventory and all of it's associated functions
 * that a user will have all clumped together into one coherent object.
 * This object will have a set of attributes that are related to the inventory such as an
 * arraylist of skills. (And that's it.... for now... dun dun dunnnnn!)
 * This object will be method centric, where most of the object will be dealing with manipulating
 * a truckload of functionality throughout the rest of the objects present within the application.

## InventoryActivity:
 * We want users to interact with our application, it just makes things a lot easier when
 * we have a proper functioning framework that the user can mindlessly use without neeeding to worry
 * and fret about using seemingly esoterric code. Therefore we have activities provided to us
 * through the android studio android framework! It is glorious!
 *
 * This is going to be the interactive framework that is going to allow the user to interact
 * with the inventory classes (and all of the things connected to said inventory class) in an
 * appropriate and managable format!


## Local:
 * In our application it is going to be essential for local saves to be incorporated through
 * some sort of mecahnsm, this class, the local class is going to be what we're actually
 * going to utilize in order to achieve this end.


## LocalPersistentObject:
 * When we want to have something saved locally this is going to be the class instantiated
 * through the application. This is going to be the entire process of making the local save
 * within the actual device of the user and then things will be alright afterwards.
 *
 * This class supports the attributes for all potential things that are needed for a local
 * persistent object such as the users, the current user, the skills, the trades and the
 * notifications associated with this all.
 *
 * The methods are truly just traditional getters and setters in typical java fashion.

## MainActivity:
 * We want an android framework that will support the ability for the user to interact
 * with our application in a very logical and easy way. So we're going to create an activity
 * that is associated with just the activities with the user. This activity is going to be
 * associated purely with the entire skill description process that the user will need to interact
 * with through our application.

## Notification:
 * This is going to be an interface in this program for the entire framework of notifications.
 * We may have many sorts of notifications that all vary throughout this application, it is our
 * goal here with this interface to (as is the goal of most interfaces) create a structural
 * framework for the interface that will actually depict the methods that MUST be present in any
 * class that implements this interface.
 *
 * This, like most interfaces, acts as a contract promising any class that implements this
 * interface WILL have these methods listed below.

## NullImage:
 * A profile is the visible representation of any particular user of our application, this is the
 * particular method in where the other users of the application will learn more about this user
 * and will decide if they wish to pursue a trade or to deny a trade or change/modify a trade with
 * the other user. Essentially this is the HUB for each paritcular user.
 *
 * Impelentation wise this class has a large collection of various private variables that are
 * bunched together in a fashion that allows quick, easy and effecient access for the users
 * of this application! Essentially this is going to be the core hub of functionalities that
 * are related to the user's profile. We will allow the values within the profile to be modified,
 * deleted, updated, changed and represent the user mroe appropriately upon the fly!
 

## Profile:
 * A profile is the visible representation of any particular user of our application, this is the
 * particular method in where the other users of the application will learn more about this user
 * and will decide if they wish to pursue a trade or to deny a trade or change/modify a trade with
 * the other user. Essentially this is the HUB for each paritcular user.
 *
 * Impelentation wise this class has a large collection of various private variables that are
 * bunched together in a fashion that allows quick, easy and effecient access for the users
 * of this application! Essentially this is going to be the core hub of functionalities that
 * are related to the user's profile. We will allow the values within the profile to be modified,
 * deleted, updated, changed and represent the user mroe appropriately upon the fly!
 

## ProfileActivity:
 * We want an android framework that will support the ability for the user to interact
 * with our application in a very logical and easy way. So we're going to create an activity
 * that is associated with just the activities with the user. This activity is going to be
 * associated purely with the profile process that the user will need to interact
 * with through our application.

## SearchResponse:

## SearchScreenActivity:
 * We want an android framework that will support the ability for the user to interact
 * with our application in a very logical and easy way. So we're going to create an activity
 * that is associated with just the activities with the user. This activity is going to be
 * associated purely with the entire search activity process that the user will need to interact
 * with through our application.

## SimpleHTTPClient:
 * In this application we're making use of elasticsearch as our database. This class
 * in particular is going to be dealing with everything to do with the actual HTTP internet
 * dealings of our application and facilitates the use of elastic search in our application.
 

## Skill:
 * A skill represents something that a person can do. In this application we have skills as the
 * primary element surrounding the entire purpose of why a user would want to obtain this app.
 * Therefore it is critical that we store details on that particular skill in an easy to access,
 * easy to modify, easy to store and easy to retrieve way. However this class when instantiated
 * will provide us with an object (for a particular skill) with all possible desirable features.
 * 
 * Implementation wise, a skill is a large set of attributes bundled together in a reasonable
 * (assumedly) fashion. We maintain proper encapsulation of these details through making these
 * attributes all private and giving getter/setter methods (very traditional).

## SkillDescriptionActivity:
 * We want an android framework that will support the ability for the user to interact
 * with our application in a very logical and easy way. So we're going to create an activity
 * that is associated with just the activities with the user. This activity is going to be
 * associated purely with the entire skill description process that the user will need to interact
 * with through our application.

## Trade:
 * Trades are the core element of our application. Without the ability to create new trade
 * objects this application would become absolutely pointless. Trades are how the users interact
 * with one another and are the main driving and drawing appeal for the users to actually
 * USE our application.
 *
 * A trade object will possess attrbutes relating two users together as actors (actor1 and actor2)
 * and then will have a list of skills which are being offered for each user, and a boolean that
 * will maintain whether or not the trade is actually being accepted or not by the users!
 * As well as if it is already completed (and fully accepted) or not.
 *
 * In terms of the methods avaliable here, we have the various methods in which we will have the
 * ability to obtain the current actors in the trade (object of trade), get offers, set (new counter
 * offers) offers, set if accepted or declined or if it is even still active or not!

## TradeList:
 * We have a trade list as one of the core features within our application. Users in our application
 * are all going to (ideally) have the goal in which case they want to trade skills with one another
 * this list is going to be THE focus of the class/object that facilitates this entire process
 * of trading with other users!

## TradeRequestActivity:
 * We want an android framework that will support the ability for the user to interact
 * with our application in a very logical and easy way. So we're going to create an activity
 * that is associated with just the activities with the user. This activity is going to be
 * associated purely with the entire trade request process that the user will need to interact with
 * through our application.

## User:
 * I suppose it might make quite a fascinating piece of contemporary art in which case we make
 * an application that is based around users without actually having any users present within
 * the application/.
 *
 * I, or rather we, are not planning to do modern art in this application. We are tryin to make an
 * application for ussers.... and so we have an ESSENTIAL CORE CLASS THAT IS GOING TO BE THE USERS
 * CLASS.
 *
 * This class is going to hold within itself all of the core functionality that the users may
 * actually need to have full functionality within our application. It holds a ton of attributes
 * all of which are PRIVATE that will store core essential data on the user, and it will
 * have methods (getters/setters) for all of these attributes that allow it so that the
 * user can have a proper flow tiwhtin the application itself.
 *
 * Code wise, think of this as a central hub for the user where this is the class that will
 * hold a bunch of other objects within itself that are associated with itself. This allows
 * very simple easy access reference throughout the rest of the program to access anything
 * related to this user. Life is simple, enjoy! :)

## UserAlreadyExistsException:
 * Suppose we have the very very dastardly case in which we have a user attempt to
 * register themselves as a user that we actually already have within out databse. This is a massive big big big       *problem
 * ad then we have the problem being addressed
 * by raising an exception. In particular this exception. This is going to be our defense mechanism
 * against having multiple users attempt to register as something such as
 * the username "XxXXXxXXxXxxXLegolasXxXxXx23248484Zx" or something obscene.

## UserDatabase:
 * A user database is going to be the object that is going to be a massive force in this
 * application. This is the massive heaving beast of a class that will be burdened with a great
 * deal of functionality associated directly with the database itself. In order for this to
 * properly function we will be making use of the popular database ElasticSearch.
 *
 * Now suppose that we have a bunch of users, we want to be able to successfully manage
 * all of the user's individually, all the users within a list like format, and then a list of the
 * modifications that we want to successfully commit to the databae. Databae, we love it.
 *
 * This class will have the ability to pull various things from the database in which case
 * the application will pull relevant information that the applicaiton desires at that current
 * point of time.