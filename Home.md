Welcome to the image-search-kotlin-manyplatform wiki!

Project Album

Goal: To have a website where I can sort an album of pictures. On this website, I can sort pictures based on dark colored, or light colored.
At the click of submit button, a chosen colored picture can appear.

Motivation: I have so many pictures in my album folder. I couldn't sort the pictures based on a category, such as, dark-colored, light-colored, two-person on picture, three-or-more person on picture. So I decided to build a program that can do that. 

About Project
This rroject is written on a public repository. It has this wiki section. It uses MIT license.

Possible applications to use to build webapp.
-Scene builder
-Import repository from Kotlin multiplatform savedCopy.

-design prototype of page.
      - A list of pictures, like YouTube that has a list of videos, their description, and can play.
-Show husband prototype, and get his input.
-Programming language will be kotlin, a buildup and modification of the kotlin multiplatform.
-Login page lead to inside page.
-Database, of users
-User subscription

-Searching through images
    -If you can make your algorithm search through images.
-A feature that you can use
    - Use AI
    - use search algorithms
    - search algorithms will be able to sort pictures based on either background, or picture with two people in it, or picture with three people in it, o picture with more than three people in it.
    - for background, algorithm can search pictures with dark background, or pictures with light background.
    - first sort pictures according to date created. Pictures will be sorted in a list. The most recent pictures will be at the front of the list. The least recent pictures will be at the end of the list.

-kind of search will be used, either uniformed search where data structure will be a queue or a stack.
-login page
-saved pictures

    -Meetings with my husband on project. For getting all information, record using voice memos.

Tasks
Program should
1. take in a folder called 'album'.
2. Pick the first file in the album.
3. Write a test for opening the file and returning grayscale values from it.
4. Run the test through the file.
5. Set a variable called n, n can be defined at the top of the file, or global.
6. Write a test like in step 3 for n files in the folder.
7. Run the test through the files.
   See steps 8 and 9 for help.
8. Get ready pointer to a file, get buffer for taking file grayscale values ready.
9. Do a while loop for n number of files;

   decrementFiles = n;
   while(n > 0){
   run step 2
   decrementFiles = decrementFiles - 1;
   n = n-1;
   }

Programming language to use;
C and kotlin
Project will be set up using socket programming with C. There will be a client and server.
Files that will be created;
Client.c, Server.c
And other helper files
Watch youtube video on connecting client and server using socket programming in C.
Ultimately, we want to launch the application on an interface, to make it visible.

Use kotlin
Modify library of kotlin multiplatform
Reason: react for interface, css for style.

Project objective:
- Program to take module containing multiple files, an album.
-User can open from the interface
-Search for a file that is dark colored.
-Program should return file

Step 0:
   - At the click of a button,
   - Program will take an album
   - Open the album
   - Sort the files
   - Dark coloured files will be above
   - Light coloured files will be beneath

Step 1:
   - Program will take a file from the run->edit configuration settings
     It will use a pointer to that file.
     Study code from C function.
     Convert code to kotlin.
     Search for 'pointer to a file in kotlin', on youtube, or on chatGPT, or stackoverflow, or other searches.
     Search for 'taking in the grayscale values from a file into a buffer' in kotlin.
     Read in the grayscale values of that file in kotlin.
     Sort values into dark mode, and light mode.
     And return values indicating which mode they are.

Step 2:


    -Do a presentation slide for this project, as you go along.


