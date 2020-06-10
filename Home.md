Welcome to the MAMC.Readiness wiki!

The structure of this application is going to be built using some industry best practices. If you want to get caught up on these you could follow along with this training series on YouTube by Tim Curry. https://www.youtube.com/playlist?list=PLLWMQd6PeGY0bEMxObA6dtYXuJOGfxSPx

We're obviously not building the same application and not doing everything the same way. We'll try to keep track of those changes here in this Wiki. 


First thing I'm to admit to is that I changed the connection to the database. 

1. TimCo Retail Manager Course Introduction - A Full Start to finish course: 
  No changes or additions.
1. Setting Up a GitHub Repository - A TimCo Retail Manager Video
    1. Our code will be here: https://github.com/IAmSequestered/MAMC.Readiness
    1. Some of the other conventions will be changed. We'll try and keep track of those too. 
     
    1. We will also be using SVN so we'll put the documentation here on how we're doing that and why. 
1. Creating a WebAPI with Authentication - A TimCo Retail Manager Video
    1. Notable Changes
        1. The database connection string was changed from the default to Readyness01_Context
        1. Code was changed to use a different connection string
            1. DefaultConnection changed to Readyness01_Context
            1. We'll be adding WhichConnectionToUse in the near future. 
            1. As part of the above mentioned change, we're going to move the connection strings to an external file. This is so we can exclude that file with its security information from source control. That hasn't been done yet.
        1. The way Tim, the course author, created the application it keeps the authentication tables in the same database and it uses the same database context as the rest of the application. We'll create a new context for the authentication information shortly.
        1. Before moving forward we're also going to be adding the SystemSettings feature to the application.
          1. We won't be  

1. Configuring Swagger in WebAPI - A TimCo Retail Manager Video
    1. Changes be done.

1. SQL Database Project - A TimCo Retail Manager Video
    1. Did it like the video except I put in the Programmability folder and then put the Stored Procedures folder under that like you'll see it in SQL Server Management Studio.

1. WPF with MVVM Project Setup - A TimCo Retail Manager Video
    1. Ain't going to actually do the WPF project. I'm creating a web only application so I'll probably have to do this with an MVC project. 
    1. [Introduction to ASP.NET MVC in C#: Basics, Advanced Topics, Tips, Tricks, Best Practices, and More](https://www.youtube.com/watch?v=phyV-OQNeRM)
        1. Don't get too carried away with routing discussion in this tutorial. When we move to .NET Core it changes. It's not that you won't need it between now and then but I can help with that part instead of you spending your time learning something that will be replaced shortly. The part about Java Script, including the part about RenderSection in the _Layout.cshtml file is something I didn't know about until I re-watched this.

1. Dependency Injection in WPF - A TimCo Retail Manager Video
    1. As we're not doing the WPF I've included some links to other posts by Tim relating to Dependency Injection (DI) to help you get a feel for it. DI is a powerful concept that's important to grasp early on. Tims [C# Dependency Injection with Autofac](https://www.youtube.com/watch?v=mCUNrRtVVWY) and this one, [Design Patterns: Dependency Inversion Principle Explained Practically in C# (The D in SOLID)](https://www.youtube.com/watch?v=NnZZMkwI6KI) 
    1. Also, we're going to use Ninject instead of Autofac. Mostly, this is because I'm used to it and a lot of my utilities and test tools utilize it already. Autofac might do everything I/we need but I'd rather spend the time making progress on the project instead of learning the differences between the two tools.
    1. [Google search for using Ninject in MVC](https://www.google.com/search?q=using+ninject+in+asp.net+mvc&rlz=1C1CHFX_enUS631US631) I was kind of amazed at how many of the links in this list I had already seen.