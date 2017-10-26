To test sqlalchemy-hana you need the test suite which is only included in the sqlalchemy git repo.

```bash
git clone git@github.com:zzzeek/sqlalchemy.git
```

The tests requires the ```pytest``` and ```mock``` packages which are easily installable via pip.

```bash
pip install pytest mock
```

Inside of the git repository you can run the pure backend tests which means pytest selects only tests related to the database connection handling and SQL statement generation. The test suite requires already existing schemas named ``TEST_SCHEMA`` and ``TEST_SCHEMA2``.

To run the tests against a HANA instance just specify the dburi with the HANA dialect and select the sqlalchemy_hana requirements to avoid testing against unsupported database features.

```bash
py.test --backend-only -v --requirements sqlalchemy_hana.requirements:Requirements --dburi hana://username:password@host:30015
```


