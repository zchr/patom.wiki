# Roadmap to the real world
There are a handful of features that I'd like to build out before suggesting other people put their eyeballs on it. Some, especially UI tweaks, are more aesthetic and shouldn't stop me from asking people to try it out. But I know I'd ask for them.

## Connections
 - [x] Modal to change the current connection
   - [x] Save button
   - [x] Save button triggers new PG client connection
   - [x] Cancel button
 - [ ] Save the last 5 connections
   - [ ] Show them in a submenu, where you can toggle between them

## Queries
 - [ ] Set shortcuts (cmd-1, ..., cmd-9)
   - Not sure how you update these... for now they could just be hard coded
 - [x] Suggest table and column names
   - When the connection is established, query `information_schema.columns` and `information_schema.tables`, which can be suggestions for the user as they type
   - [ ] Add a button to refresh this information--or automatically refresh it after every write query
 - [ ] Show information on query time and number of results


## UI 
Nice to have, less necessary
 - [x] Results table: contain in a dock, not a footer
   - This would let the user quickly close it and change the height
   - [ ] Change the width or center so small tables don't look beyond weird
 - [ ] Results table: freeze header to the top
   - [ ] Right click on a header to copy the column/sort it
 - [ ] Results table: highlight the row you hover over
 - [ ] Button to (or automatically) open connection modal upon opening a new .sql file
 - [ ] Style errors. Right now it's just big text where you'd expect a results table