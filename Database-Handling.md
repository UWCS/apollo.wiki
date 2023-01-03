> There are currently some problems with the database schema, so downgrading may not work perfectly. These shall be fixed soon.

We use SQLAlchemy for queries and Alembic for migration management. We use SQLAlchemy to write DB queries and it links objects and the data stored in the DB tables. If you are unfamiliar, SQLAlchemy queries are fairly directly comparable to SQL, and result in Python objects that are a whole lot easier to work with:

```python
db_session.query(Announcement)
.where(Announcement.id == announcement_id)
.first()
```

*Models*, the classes that define the DB schema, are found in `/models/`. They define the Python classes that are equivalent to the SQL tables (see `models/votes.py` for a fairly complete example).  It also defines shorthands for getting related objects. To get objects linked by a foreign key, you define a `relationship`, which becomes shorthand for that link, instead of writing another SQL query. 

*Migrations* are the way we add new features and tables to the database, while still keeping the old data. When you ran this bot, you ran `alembic upgrade head`, which runs all the migrations from `base` (nothing) to `head` (latest version). The code from each migration is stored within `/migrations/versions`. Each migration describes the changes to upgrade to a version (usually creating a new table or adding a new field/column), and how to downgrade from that version (usually dropping tables). 

You can create a migration by running `alembic revision -m "<summary>"` which creates the template file. You can let Alembic autogenerate the migration with `alembic revision --autogenerate -m "<summary>"`. This is usually good enough, but check it carefully, making sure it drops enums and constraints as well as tables.

## Creating a Migration
  1. Create your model in `/models`
  2. Import it from `/models/__init__.py` (so Alembic knows it exists)
  3. Run `alembic revision --autogenerate -m "<summary>"`
  4. Check the newly created upgrade and downgrade is correct
  5. Upgrade your database with `alembic upgrade head`

## SQLite
Due to differences between SQLite and Postgres, we recommend you use Postgres for development, as that is what we use once deployed. SQLAlchemy and Alembic do a fairly good job of being agnostic between drivers, but they certainly aren't perfect.

The major example of this is altering tables, tables cannot be directly altered to remove a column or a constraint (e.g. foriegn key), so a new table must be created, data copied and edited across, and the old one replaced. Thankfully, Alembic can handle this for us, with a batch operation:

```python
with op.batch_alter_table("<table>") as bop:
    bop.drop_column("<column>")
```

Note: batch operations automatically become normal alter commands instead of copy and move on drivers that support alter, such as Postgres.