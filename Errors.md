Property fields not found in config
------------

This error may be if you bad configured validate array. Chek key fields in config array.
Example
<pre>
'actions' => [
    'index' => [
        'get' => [
            'fields' => [
                'params1' => null,
                'params2' => null
            ],
        ]
    ],
]
</pre>
