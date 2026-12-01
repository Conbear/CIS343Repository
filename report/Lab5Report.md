It is not fully implimented and is not working.
I have been trying to get it to work for over 40 hours and I have not 




Test 1

var a = "global a";
var b = "global b";
var c = "global c";
{
    var a = "outer a";
    var b = "outer b";
    {
        var a = "inner a";
        print a;
        print b;
        print c;
    }
    print a;
    print b;
    print c;
}
print a;
print b;
print c;

expected result:
inner a
outer b
global c
outer a
outer b
global c
global a
global b
global c

Actual result:
nothing was displayed

Lots of work still needs to be done on it since nothing that was attempted to be implimented so far has worked.