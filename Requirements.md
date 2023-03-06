# What you need:

1. An installation of Python 3.7 or higher.
2. Required Python libraries: pandas, requests, beautifulsoup4, lxml, openpyxl.
3. An Excel file to use as your binder with the following columns: Card Name, Expansion Set, Set ID, Card Version, Rarity, Set Number, Price, Timestamp, URL.
4. Internet access for updating prices from cardmarket.com.


## Additional information may include:

* The excel file should be saved as a .xlsx file format.
* The Card Name should be written exactly as it appears on the card, including any special characters and spaces.
* The Expansion Set refers to the name of the set where the card belongs, and should be written without any spaces (e.g. "BaseSet").
* The Set ID is the unique identifier code for the set, which can usually be found on the bottom right corner of the card.
* The Card Version column can be left blank if the card does not have any special versions (such as holographic or reverse holo).
* The Rarity column is currently not required, but will be added in future updates to allow users to categorize their cards based on rarity.
* The Set Number should be written with leading zeros if necessary, to ensure that all cards are numbered consistently with 3 digits (e.g. "001").
* The Price column will be automatically updated by the app using cardmarket.com's 7-day average price for each card.
* The Timestamp column will be automatically updated by the app with the date and time when the Price was last updated.
* The URL column is optional, but can be manually added or generated automatically by the app using the card's information in order to quickly access the card's information on cardmarket.com.
### Overall, the app is designed to make it easy for Pokémon TCG collectors to keep track of their collection's value and update their prices quickly and accurately.