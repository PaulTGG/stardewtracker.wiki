[Ultra Web Server](https://www.pilotlogic.com/sitejoom/index.php/projects/ultra-web-server.html) is a self-contained, all-in-one web server + database app that you can run on Windows.  If you're a normal human being, and you don't have a dedicated server to run this, read on.

Step 1. Download a copy of the "mysql_database_import_file.sql" file from the "database_import_scripts" folder, as well as the "website_files_(mysql)" folder.

Step 2. Download Ultra Web Server (or "UWS", which should save me some typing), and run Apache, and MySQL (check their website for instructions on how to do that, and remember to allow it through your firewall - I don't think you have a choice.  When you run Apache, your web browser should pop up and show the home page of the web server.  Leave it open for now.

Step 3. In the UWS interface, open "myphpadmin".

Step 4. Click on "Import."

Step 5. "Browse" to the .sql file from step on, and select it.  Click "Go" at the bottom of the page.  You should now have a database called "stardewtracker" show up in the list on the left-hand side.

Step 6. Click the "stardewtracker" database.

Step 7. Click "Priveleges" at the top.

Step 8. Add a user.  Make the username and password "stardew," and select "Local" for the host (the word "localhost" should appear in the host field).

Step 9.  Make sure the "grant all privileges" checkbox is checked, and click "Create" (I think it's "create."  I'm doing this from memory.  I'll clean it up later.)

Step 10. Back at the UWS interface, click on the "www" item in the main window.  That should open a folder.

Step 11. Copy the "website_files_(mysql)" into the folder that opened.

Step 12 (optional). Rename that "website_files_(mysql)" folder to something not stupid.

Step 13. Go back to your web browser, and refresh the page.  The folder you just added should appear in the list on the page.  Click that, and you're in.