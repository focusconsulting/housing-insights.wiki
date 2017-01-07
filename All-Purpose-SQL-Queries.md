A running list of all-purpose, Postgres-specific queries for general data analysis and organization.  

## Print all table names in a database
`SELECT table_name FROM information_schema.tables WHERE table_schema ='public';`

You can also use `\dt`, but this prints out extra columns. 

## Print all column names in a table
`SELECT column_name FROM information_schema.columns WHERE table_name='YOUR TABLE NAME HERE';`

You can also use `\d + [TABLE NAME]`, but this prints out extra columns. 

## View all Postgres commands
`\?` 

## Disable paging (print full query output)
`\pset pager off`