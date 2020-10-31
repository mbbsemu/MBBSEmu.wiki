MajorBBS & WorldGroup modules make heavy use of Btrieve databases.

Before continuing, please read information about [Btrieve database format located here.](https://github.com/enusbaum/MBBSEmu/wiki/Btrieve-File-Format])

# Conversion

When a module attempts to load a Btrieve database for the first time, MBBSEmu loads the associated database `.DAT` file. It then reads in the entire database and converts it to a [SQLite database](https://www.sqlite.org/index.html) with the same name but with a `.DB` extension.

The database is created with three tables that describe all the data within it
* metadata_t
* keys_t
* data_t

# The `metadata_t` table

This table contains metadata information about the file, analogous to the file header in the Btrieve `.DAT` file. The schema is as follows

`CREATE TABLE metadata_t(record_length INTEGER NOT NULL, physical_record_length INTEGER NOT NULL, page_length INTEGER NOT NULL);`

The `record_length` field is the length of all the records stored in the database, in the `data` column in `data_t` table.

The `physical_record_length` is the length of each physical record in the Btrieve file, and stored for informational purposes and not used by MBBSEmu.

The `page_length` is the length of each page in the Btrieve file, and likewise stored only for information purposes and not used by MBBSEmu.

***

There is only one row in this table which contains the metadata for the entire database.

# The 'keys_t' table

This table contains information about all the keys in the database. Each Btrieve database defines at least one key and these are all stored in `keys_t`

The schema is as follows:

`CREATE TABLE keys_t(id INTEGER PRIMARY KEY, number INTEGER NOT NULL, segment INTEGER NOT NULL, attributes INTEGER NOT NULL, data_type INTEGER NOT NULL, offset INTEGER NOT NULL, length INTEGER NOT NULL, null_value INTEGER NOT NULL, UNIQUE(number, segment));`

The `number` field is the key number. Keys are numbered 0 -> N.

The `segment` field is the segment of the key, numbered 0 -> N. A key may contain multiple segments and these are known as composite keys. Composite keys would have the same `number` field but incrementing `segment` fields.

The `attributes` field is analogous to the Btrieve attributes. [See here](https://github.com/enusbaum/MBBSEmu/wiki/Btrieve-File-Format#key-attributes)

The `data_type` field is analogous to the Btrieve data type. [See here](https://github.com/enusbaum/MBBSEmu/wiki/Btrieve-File-Format#key-data-types)


