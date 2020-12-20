```
#!/usr/bin/python3
# Django web program
# File located (in a Django file structure): example-project/example/hello.py
# wiki ref: Thif file linked from _Django Project_

from django.http import HttpResponse
from django.shortcuts import render
import operator

def hello(request):
    d = {"t1": "T1 text",
         "t2": "T2 text"}
    return render(request, "home.html", d)

def count(request):
    fulltext = request.GET["fulltext"]
    split = fulltext.split()

    worddictionary = {}
    for word in split:
        if word in worddictionary:
            worddictionary[word] += 1
        else:
            worddictionary[word] = 1

    wordlist = sorted(worddictionary.items(), key=operator.itemgetter(1), reverse=True)
    d = {"fulltext": fulltext,
         "count": len(split),
         "dictionary": wordlist}

#   print(fulltext)
    return render(request, "t_count.html", d)

def about(request):
#   d = {"t1": "T1 text",
#        "t2": "T2 text"}
    return render(request, "about.html")
```