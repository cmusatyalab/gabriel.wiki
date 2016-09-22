Commits after Gabriel **mobisys2016submission** release break backward compatibility with past Android Client. 

The old video transmission protocol of 

    len(header)
    len(data)
    header
    data

has been changed into
 
    len(header)
    header
    len(data)
    data

Please remember to update old Android client when moving to newer Gabriel versions.