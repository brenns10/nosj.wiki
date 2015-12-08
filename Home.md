API Design Document
===================

Code Example
------------

In an ideal world, here is how I would like to be able to use Nosj:

```c
    void print_tweet(int id) {
      wchar_t *json = NULL, *tweet = NULL;
      json_token *tokens = NULL;
      json_parser result;
      size_t value, length;
      
      json = get_tweet(id); // gets a Twitter JSON response
      
      // Initial parse to get memory requirement.
      json_parser res = json_parse(json, tokens, 0);
      if (res.error != JSONERR_NO_ERROR) {
        json_print_error(stderr, res);
        return;
      }
      
      // Actually store parsed results.
      tokens = calloc(res.tokenidx, sizeof(json_token));
      res = json_parse(json, tokens, res.tokenidx);
      
      // Check that the root is an object.
      if (tokens[0].type != JSON_OBJECT) {
        fprintf("The JSON input was not an object.\n");
        goto cleanup_tokens;
      }
      
      // Query the object for a key.
      value = json_object_get(tokens, 0, "tweet");
      if (value == 0) {
        fprintf("The \"tweet\" key was not found in the object.\n");
        goto cleanup_tokens;
      }

      // No errors here since string must be valid in order to have been parsed.
      length = json_string_load(tokens, value, tweet, 0);
      tweet = malloc(length + 1);
      json_string_load(tokens, value, tweet, length);
      printf("Tweet: %s\n", tweet);
      
      // Free
     cleanup_username:
      free(username);
     cleanup_tokens:
      free(tokens);
    }
```

As you can see, it's not without boilerplate, but that's just C.  In particular,
I would like to maintain some semblance of "controlled" allocation of memory.
The idea here is that C forces the programmer to manually allocate memory.
Either you can do this in a willy-nilly, poorly thought out way that heavily
decreases locality, or you can think more, allocate less, and end up with nicer
code.

The steps of the code:
- Parse the JSON into tokens.
    - In particular, you do one pass to determine the memory requirement.
    - Then do another pass to actually store the data.
- Check the root value (index 0) to see what type it is.  Typically you'll look
  for an object.
- Use a function to "query" the object.
    - Note that in particular, this uses no (dynamic) memory.  My idea is that
      most uses of JSON simply require getting a few bits of data out of an
      object or list.  Building a whole in-memory hash-table structure just for
      you to get those few keys or values is fairly useless.
    - So the idea of this function would be that it simply does a linear search
      of the dictionary, and return the index of the matching value.
- Use a function to "load" the value (in this case, a string).
    - Note again that there is one call to get the memory requirement, followed
      by memory allocation, followed by another call to actually load it.

I like this sort of API design because it does not try to mimic any other
language.  C is not Python -- you shouldn't be calling a single function to load
a huge nested JSON object structure into memory, allocating all over the place
etc.  Nobody wants to deal with some reference counting garbage collector just
to parse some JSON in C.

Function List
-------------

Here is an overall list of what functions I'd like to include:

- `json_parse(json, tokens, n)` - for taking a JSON string and parsing it into
  tokens.
    - First call returns memory requirement.
    - Second call will do the parsing.
- `json_number_load(json, tokens, index)` - return the number corresponding to a token
- `json_string_match(json, tokens, index, other_string)` - check if a certain
  token is a string that matches `other_string`.
- `json_string_load(json, tokens, index, buffer, n)` - load a string into memory
    - returns the number of characters processed.
- `json_array_get(json, tokens, index, list_index)` - return the index of the
  token at index `list_index` in the JSON list.
- `json_array_length(json, tokens, index)` - return the length of the array
- `json_array_load(json, tokens, index, buffer, n)` - loads at most `n` indices
  into a buffer so that you can index in constant time.
- `json_object_get(json, tokens, index, key)` - returns the index of the value
  associated with that key in an object, via linear search
- `json_object_length(json, tokens, index)` - returns the number of key, value
  pairs in an object
- `json_object_load(json, tokens, index, buffer, n)` - loads the dictionary with
  into some in-memory structure that offers more efficient querying.  I have yet
  to determine what sort of structure.  Hash table is memory inefficient, but
  fast querying (hypothetically).  Sorted list would be nice, but only brings
  access time down to `log n`, which may not be worth the `n log n` sorting and
  `n` additional memory.