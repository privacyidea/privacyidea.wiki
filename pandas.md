## Technical Thoughts

We can import the audit table as a DataFrame to pandas like this::

    from pandas import DataFrame
    from sqlalchemy import engine
    result = engine.execute("select * from pidea_audit")
    rows = result.fetchall()

    df = DataFrame(rows, columns=result.keys())

Now we can start to pull statistics information from the database and also put them into plots like, 

### the most often used token serial:

    df['serial'].value_counts().plot(kind='barh', rot=10)

### Who were the active administrators?

    df.administrator.dropna().value_counts().plot(kind="bar")

### Statistics about validate-requests

The most interesting part might be to get information about user authenticating, failing to authenticate, which user authenticates etc.

    validate = DataFrame(engine.execute("select * from pidea_audit where action like '%% /validate/check'").fetchall())

So we can return the number of successful authentications and failed authentications:

    validate.success.value_counts()

And we can get the user with the most failed requests:

    In [130]: validate.groupby(['user', 'success']).size()
    Out[130]: 
    user    success
            0             9
            1            37
    daemon  1          4231
    deamon  0             2
    dtype: int64

The user *daemon* had 4231 successful authentications and 2 unsuccessful authentications.

Plot it:

    validate.groupby(['user', 'success']).size().plot(kind="bar")

#### Only plot failed requests:

To filter the DataFrame for only failed requests:

    validate[validate.success==0]  

or

    validate[validate.success.isin([0])]

Then plot the graph

    validate[validate.success==0].groupby('user').size().plot(kind="bar")

or by serial

    validate[validate.success==0].groupby('serial').size().plot(kind="bar")

## PIN resets and other administrative actions

Interesting question is: what is the helpdesk doing. Where is the money lost?

This are all administrator actions. But these also contain things like GET /realm...

    df.administrator.dropna().groupby(df.action).size().plot(kind="barh")

We probably only want to see the token actions. POST/GET /token/*
We could do it this way:

    df[df.action.isin(["POST /token/init", "DELETE /token/<serial>"])].groupby(df.action).size().plot(kind="bar")

Then we need to define the list of (Helpdesl)-Actions, we want to see in the statistics.