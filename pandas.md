## Technical Thoughts

We can import the audit table as a DataFrame to pandas like this::

    from pandas import DataFrame
    from sqlalchemy import engine
    result = engine.execute("select * from pidea_audit")
    rows = result.fetchall()

    DataFrame(rows, columns=result.keys())
