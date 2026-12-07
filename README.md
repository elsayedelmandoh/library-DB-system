# library-DB-system

A database-design project for a library: the logical ERD, the physical schema, the class diagram and the SQL that creates the tables.

## What the notebook covers
`lib_sys.ipynb` is the whole write-up, in order:

1. **Logical ERD** - the entities Book, Author, Borrower and Transaction. Transaction is the weak entity: it exists only through a book and a borrower. Book to Author, Borrower to Transaction and Book to Transaction are each one-to-many.
2. **Physical schema** - four tables with their columns and keys, including the two foreign keys `BookID` to `Book(ISBN)` and `BorrowerID` to `Borrower(BorrowerID)`.
3. **Class diagram** - the same four classes with attributes and methods: `displayInfo()`, `checkAvailability()`, `displayBio()`, `displayContactInfo()`, `displayTransactionDetails()`.
4. **SQL** - `CREATE TABLE` for Book, Author, Borrower and Transaction.
5. An abstract of the project.

## Tables
| table | columns |
|---|---|
| Book | ISBN (PK), Title, Genre, QuantityAvailable |
| Author | AuthorID (PK), Name, Bio |
| Borrower | BorrowerID (PK), Name, ContactInfo |
| Transaction | TransactionID (PK), BookID (FK), BorrowerID (FK), CheckoutDate, ReturnDate |

## Diagrams and deliverables
| file | what it is |
|---|---|
| `lib_sys.ipynb` | the write-up, the diagrams as text and the SQL |
| `erd.eddx`, `erd.pdf` | entity-relationship diagram |
| `schema.eddx`, `schema.pdf` | schema |
| `class_diagram.eddx`, `class.pdf` | class diagram |
| `OOP_PROJECT[1].docx`, `OOP_PROJECT[1].pdf` | the project document |
| `Presentation.pptx`, `Presentation.pdf` | the presentation |

The `.eddx` files open in draw.io.

## Author

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
