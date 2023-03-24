### LocalDB
PROS:
+ Free!
+ Default choice!
+ Easy! Setup is fully automated by PraxisMapper when run standalone.
+ Very simple to migrate to SQL Server if you grow.

CONS:
- No way to edit the database externally to adjust some config values.
- Requires some effort if you’re using IIS
- Same limits as SQL Server Express
- Easy setup is Windows only for now.
- Must run on the same PC as PraxisMapper.

**Summary: Intended to be the gateway option, LocalDB lets you use PraxisMapper right away without worrying about more complicated setup to start.**

### MariaDB
PROS:
+ Free!
+ No limitations!
+ Works better loading from geomData files.

CONS:
- Requires a manual install and a small amount of config

**Summary: MariaDB is the best overall choice for PraxisMapper's backend.**

### SQL Server
PROS:
+ Fastest, probably(pending some research)
+ Commercial levels of support from Microsoft
+ Seems to work better loading directly from PBF

CONS:
- complex setup, potentially expensive.
- Express, the free version, is limited on usable disk space, CPU Power, RAM.
- Eats a lot of disk space compared to MariaDB

**Summary: Microsoft SQL Server is a solid alternative to MariaDB as the PraxisMapper database. Specifics on if/where it's better are unknown.**

### PostgreSQL
PROS:
+ Very popular among typical OSM applications

CONS:
- everything else. Very complex, very involved, lots of specific syntax, performance depends on your settings.

**Summary: This was added as an early decision because of its ubiquity in other OSM applications, and hasn't been built on or thoroughly tested since then. PraxisMapper will probably connect to a PostgreSQL database, but it'll likely need to be created manually to get it fully working. Not recommended**