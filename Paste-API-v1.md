All API calls live under a base url of /api/v1/

# POST /paste
Create a new paste

## Parameters
Encoding is standard for encoding

* username - Username that's pasting this
* channel - channel announcement identifier, optional
* description - Subject of the paste
* language - language of the paste, currently stored but unused.  qw/perl perl4 perl5.5 perl5.6 perl5.8 perl 5.10 perl 5.12 perl5.14 perl5.16 perl5.18 perl5.20 perl5.22 perl5.24 text/
* expire - How many hours should this paste be alive for
* paste - Contents of the paste itself

## Returns
```javascript
{
  "url": "https://perlbot.pl/pastebin/foobar", 
  "id": "foobar"
}
```

# GET /paste/:id
Get contents of a paste

## Returns
```javascript
{
 "paste": "paste contents...", 
 "when": "2017-01-01T00:00:00Z", 
 "username": "simcop2387", 
 "description": "I broke this", 
 "output": "hello world",
 "language": "perl4"
}
```

# GET /channels
Get information about supported announcement channels

## Returns
```javascript
{"channels": [
  {"id": "localhost:perlbot:#perl",
   "name": "Freenode #perl",
  },
  ...
]}
```