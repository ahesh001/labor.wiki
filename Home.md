# LaborTracker

LaborTracker is a browser-based dispatch and labor dashboard for managing deliveries, crew assignments, work hours, and basic labor costs. [Open the live app](https://labortracker-cab93.web.app/).

The app includes a fictional demo workspace with 12 deliveries, four crew members, and eight work entries. You can explore it without using real customer data. The current release tracks deliveries from Pending to In Transit to Delivered, records work hours, shows crew progress, and exports CSV files.

- [Walkthrough](https://github.com/ahesh001/labor/wiki/Walkthrough): step-by-step instructions for the main tasks.
- [Data and access](https://github.com/ahesh001/labor/wiki/Data-and-Access): how browser storage, demo roles, and Firebase sign-in work.
- [Development](https://github.com/ahesh001/labor/wiki/Development): how to run, test, and build the app.

**Current release boundary:** workspace records are stored in the current browser. A signed-in account does not yet synchronize deliveries and timesheets with other devices or team members. Export important records before clearing browser storage.