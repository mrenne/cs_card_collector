# Computer Science Card Collector

A digital card-collecting game for high school students learning concepts from the [CSTA K–12 Computer Science Standards](https://csteachers.org/pk12standards/view/?g=HS). Students open card packs, flip each card to learn a concept, and answer a quiz question to keep it. Their goal is to fill a binder with all 40 cards.

## How it works

- Each pack has 5 cards: 3 common, 1 uncommon, and 1 rare (with a 1-in-10 chance of a legendary instead).
- Students flip one card at a time and answer a multiple-choice question about it. A correct answer adds the card to their collection.
- The **Card Binder** shows the collection as 9-card binder pages, filterable by strand.
- **Download** in the binder saves a standalone web page of the student's collection (name, date, progress by strand, and every card). Students can hand this file in to show their progress.

The 40 cards cover five strands:

| Strand | Example concepts |
|---|---|
| Algorithms & Design | Binary Search, Recursion, Big O, Neural Networks |
| Programming | Boolean Logic, Inheritance, APIs, Polymorphism |
| Data & Analysis | SQL SELECT, Data Cleaning, Overfitting, Compression |
| Systems & Security | IP Addresses, Encryption, Firewalls, Zero-Day Exploits |
| Computing & Society | Net Neutrality, Digital Divide, Accessibility, Quantum Computing |

## Two ways to use it

### 1. Web app (computers, tablets, phones)

The online version isn't available yet. A link will be added here when it is. It will work in any modern browser and need no install or account.

### 2. Offline (no internet needed)

1. On this page, click **Code → Download ZIP**.
2. Share the ZIP with students (LMS, shared drive, USB).
3. Students unzip it and double-click `index.html` to open it in their browser.

Everything is in that one file, with no internet connection or server needed.

## Notes for teachers

- **Student names:** the game asks for a name on first launch. Each name gets its own saved collection, so several students can share one computer. Students can switch names with the **Change** button on the home screen.
- **Where progress is saved:** collections are saved in the browser on that device. They don't follow a student to a different computer, browser, or between the online and offline versions. Clearing browser data erases them. The downloaded collection file is the way to hand in or keep a record of progress.
- **Browsers:** Chrome, Edge, and Firefox all work, online and offline. Safari may not save progress when the file is opened offline, so use the web app on iPads and Macs once it is available.
- **No data collection:** the game sends nothing over the network. Nothing leaves the student's device unless they choose to share their downloaded collection file.

## Customizing the cards

All card content is in `index.html`, in the `CARDS` list near the top of the `<script>` section. Each card has a name, strand, rarity, description, question, four answer choices, and the index of the correct answer (counting from 0). Edit or add entries and save the file.

To show a card's CSTA standard on the card (the third slot under the art), add a `std` field, for example `std:'3A-AP-13'`. Cards without one show their card ID instead.
