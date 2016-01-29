h2. Property fields not found in config

This error may be if you bad configured validate array. Chek key fields in config array.
Example
<pre>'actions' => [
    'index' => [
        'get' => [
            'fields' => [
                'params1' => null,
                'params2' => null
            ],
]],]
</pre>
Code

@your code goes in here@

Note: There can't be empty lines in the block of code.

<pre>
curl -XPUT 'http://localhost:9200/twitter/user/kimchy' -d '{ "name" : "Shay Banon" }'

curl -XPUT 'http://localhost:9200/twitter/tweet/1' -d '
{
    "user": "kimchy",
    "postDate": "2009-11-15T13:12:00",
    "message": "Trying out Elasticsearch, so far so good?"
}'

curl -XPUT 'http://localhost:9200/twitter/tweet/2' -d '
{
    "user": "kimchy",
    "postDate": "2009-11-15T14:12:12",
    "message": "Another tweet, will it be indexed?"
}'
</pre>