This is (fairly) accurate, as of February 9, 2026.  (Later releases of UWS, or later database scripts, or a zillion other things, could make this not work.)

[Ultra Web Server](https://www.pilotlogic.com/sitejoom/index.php/projects/ultra-web-server.html) is a self-contained, all-in-one web server + database app that you can run on Windows.  If you're a normal human being, and you don't have a dedicated server to run this, read on.

Step 1. Download a copy of the "mysql_database_import_file.sql" file from the "database_import_scripts" folder, as well as the "website_files_(mysql)" folder.

Step 2. Download Ultra Web Server (or "UWS", which should save me some typing), and run Apache, and MySQL (check their website for instructions on how to do that, and remember to allow it through your firewall - I don't think you have a choice.  When you run Apache, your web browser should pop up and show the home page of the web server.  Leave it open for now.

Step 3. In the UWS interface, open "phpMyAdmin" on the right-hand side.

Step 4. When the site loads (it can take a while if it's the first time it's been opened), click on "Import" at the top.

Step 5. Click "Browse", and find the .sql file from step one.  Click "Import" at the bottom of the page.  Once it's finished importing, you should have a database called "stardewtracker" show up in the list on the left-hand side.  (If it doesn't show up, use the "Reload navigation panel" button at the top of the left-hand panel.)

Step 6. Click the "stardewtracker" database.

Step 7. Click "Privileges" at the top.

Step 8. Click "Add user account".  Make the username and password "stardew," and under the "Host name" dropdown, select "Local" (the word "localhost" should appear in the field next to the drop-down).

Step 9.  Make sure that "Grant all privileges on database stardewtracker" is checked, and click "Go" at the bottom of the page.

Step 10. Back at the UWS interface, click on the "Dir ROOT WWW" item in the main window.  That should open a folder.

Step 11. Copy the "website_files_(mysql)" into the folder that opened.

Step 12 (optional). Rename that "website_files_(mysql)" folder to something not stupid.

Step 13. Go back to your web browser, and refresh the UWS home page.  The folder you just added should appear in the "Served Subdirectories" list on the home page.  Click that, and you're in.