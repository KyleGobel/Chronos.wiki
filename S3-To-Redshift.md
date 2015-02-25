The pattern I use when copying data from S3 to Redshift is as follows:

##Gather a list of files from s3 (default 100 at a time) from the data directory


##Move them to a processing folder in S3.

This step is for concurrency reasons, we want to run the copy on a known set of files, we don't want new files coming into the data directory while we're processing the existing files, it gets weird keeping track of them if we're copying over more than one file at a time, and using manifests or storing the last copied file is trickier.

Since this method uses a static processing folder, we require a distributed lock so all other applications don't try to dump more files into the processing directory while we're doing our work in it.  (Redis makes this easy)

##Run the copy command on that processing folder to insert the data into a redshift staging table.

We begin a redshift transaction, and create a temporary staging table like the destination table.  We then copy the data into the staging table.

##Delete rows from the destination table where ``row`` = ``staging table row``

This is the first step in merging the data into the existing table while avoiding duplicates.  Redshift doesn't enforce any constraints, so we simply define our primary key columns in code, and then we run a statement to delete all the rows in the destination table where the primary key columns are the same in the staging table.  This is all done within the transaction, so if anything goes wrong we're not out any data.

##Merge the staging table into the destination table

Here we copy the whole staging table into the destination table (there will be no duplicates since we just got rid of them all in the step above)

## Drop staging table and end transaction

## Copy the whole processing directory to the completed directory if operation was successful.

If all went well (no errors), we'll copy the files that were just processed into another s3 folder which houses all of the processed data.  Eventually later on you'd probably want to glaciar store this data.

## If there was any error on anything, we move the files from the processing directory to the error directory

We also have an error directory defined.  This is why we only copy about 100 files at a time.  Without a lot of extra work the library has no idea which file caused the failure, so we simple move everything over to the error directory and we'll look at the stl_load_errors manually later and find the culprit, and eventually fix the file, and move it back into the data folder where the files will be attempted to be processed again.

Our typically S3 folder structure might look like this

```
myproduct-bucket\
    \logs
        \impressions --the type of our data
            \logdrop --this is our data directory
            \processing --our processing directory
            \processed --our completed directory
            \error --files that caused an error
        \clicks
           \logdrop
           ... and so on
```

Since S3 works in prefixes, we normally use dates as prefixes just to help organize the data, the prefix will be maintained as the files get moved around to the different s3 directories.  An example file might look like this

```
myproduct-bucket\logs\impressions\logdrop\2015-02-25\machine_name\impression_data-20150215-10:58:345.30.txt.gz
```

Everything after ``logdrop\`` will stay the same regardless of what directory we move it to

Here's a link to the method that does this madness
https://github.com/KyleGobel/Chronos/blob/master/src/Chronos.AWS/S3.cs#L144

