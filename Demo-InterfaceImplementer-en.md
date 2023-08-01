**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Demo: InterfaceImplementer

The program shows how to use the built-in web server to generate class source files. For demonstration purposes, let's solve a simple problem: generate implementations of simple interfaces without methods into classes that also implement the `System.ComponentModel.INotifyPropertyChanged` interface.


You can install it [here](../releases/download/v1.1.10/InterfaceImplementer-1.1.10-7z.exe): unzip the archive and run `Net.Leksi.E6dWebApp.Demo.InterfaceImplementer.exe`.

Sources are [here](../tree/master/Demo/InterfaceImplementer)

### Description

When the program starts, a console window opens:
![Console window](7.png)

You can enter the path to any assembly, as long as the local assemblies it needs are in the same directory. Let's press **Enter** right away, and the assembly of the application itself will be considered. An enumerated list of interfaces that meet the conditions specified at the beginning of the article will be displayed.
![Console window](8-1.png)

Enter the desired number, press **Enter**,
![Console window](9.png)

After processing, a notebook opens with the result. For ease of demonstration, we write it to a temporary file, in practice, of course, it must be written to a special project.
![Notepad](10.png)

In order to make sure that everything went well, we will paste the resulting code into the **Visual Studio** editor, and make sure that there are no problems, and everything is nicely formatted.
![Visual Studio](6.png)

**Before:** ([Demo:Helloer](Demo-Helloer-en)) **Start:**([Overview](Overview)) **Next:**([Demo:UnitTesting](Demo-UnitTesting-en))