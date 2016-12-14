# Installing and Setting up DynamoDB Local

This [link](https://aws.amazon.com/blogs/aws/dynamodb-local-for-desktop-development/) goes over the basics for how to install the local dynamoDB client. 

A rough summary is: 

1. Download the tar file that contains all of the java jars located [here](http://dynamodb-local.s3-website-us-west-2.amazonaws.com/dynamodb_local_latest.tar.gz)
2. Create a directory where you want your local dynamoDB to live. I suggest ~/dynamoDB
3. Untar everything inside that directory and create a run.sh script for convenience in directory that you untar'd: 
    
    ```bash
    #!/bin/bash  
    java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb
    ```

4. After running the local DB create the users table.
  1. Go to localhost:8000/shell
  2. Enter the following javascript in the shell:
  ```javascript
  var params = {
    TableName: 'users',
    KeySchema: [ // The type of of schema.  Must start with a HASH type, with an optional second RANGE.
        { // Required HASH type attribute
            AttributeName: 'email',
            KeyType: 'HASH',
        }
    ],
    AttributeDefinitions: [ // The names and types of all primary and index key attributes only
        {
            AttributeName: 'email',
            AttributeType: 'S', // (S | N | B) for string, number, binary
        }
    ],
    ProvisionedThroughput: { // required provisioned throughput for the table
        ReadCapacityUnits: 1, 
        WriteCapacityUnits: 1, 
    },
};
dynamodb.createTable(params, function(err, data) {
    if (err) ppJson(err); // an error occurred
    else ppJson(data); // successful response

});
```
Alternatively, through bash:
```
#!/bin/bash

aws dynamodb create-table --table-name users --attribute-definitions AttributeName=email,AttributeType=S --key-schema AttributeName=email,KeyType=HASH --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1 --endpoint-url http://localhost:8000
```

Congrats! The local database is up and running and you can use it for your development! 