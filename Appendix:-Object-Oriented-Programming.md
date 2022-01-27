# Object Oriented Programming

Unlike C, C++ has capabilities built in for working with objects. The fastest way to describe what an object is and how to use it is to compare it to a `struct` in C.

In C, at some point you will probably want to use a `struct`. A `struct` is a container where you can put in multiple variables and name them for easier reference down the road.  Let's look at an example.

```c++
struct Member
{
    int age;
    int id;
    char gender;
    int paid;
};
```

Having an "id" rather than a "name" would be pretty weird, but it will save the example from having to deal with string and copying memory. Anyway, in our membership program, we can now have a function called `CreateMember`.

```c++
struct Member createMember(int age, int id, char gender)
{
    struct Member newMember;
    newMember.age = age;
    newMember.id = id;
    newMember.gender;
    newMember.paid = 1;
    return newMember;
}
```

There are optimizations that could be done but this is just an example of how you can work with `struct` data. Anyway, we can create our member. Let's add a couple functions for interacting.

```c++
void increaseAge(struct Member& member)
{
    member.age = member.age + 1;
}

void memberHasPaid(struct Member& member)
{
    member.paid = 1;
}

void setMembershipExpired(struct Member& member)
{
    member.paid = 0;
}
```

Not a lot of functions, but it gets an idea across. Let's write a short program of us interacting with a couple members.

```c++
struct Member alice;
alice = createMember(30, 0, 'f');
struct Member bob;
bob = createMember(20, 1, 'm');

// Alice just became a year older
increaseAge(alice);

// Bob has stopped paying for his membership
setMembershipExpired(bob);
```

So it is pretty straight forward, we have a `struct` which contains membership data, and we have a few functions that allow us to manipulate this data. Someone at some point looked at this realized that all our functions only work with `struct Member`, they are related to one another. So why not actually add the functions themselves to the struct and call them directly? At this point objects were born. In C++ we are now able to update our `struct` to look like this.

```c++
struct Member
{
    int age;
    int id;
    char gender;
    int paid;

    Member(int age, int id, char gender)
    {
        this->age = age;
        this->id = id;
        this->gender = gender;
    }
    void increaseAge()
    {
        age++;
    }
    void memberHasPaid()
    {
        paid = 1;
    }
    void setMembershipExpired()
    {
        paid = 0;
    }
};
```

Now to do the exact same thing that we did above it would look like this:

```c++
Member alice(30, 0, 'f');
Member bob(20, 1, 'm');

// Alice just became a year older
alice.increaseAge();

// Bob has stopped paying for his membership
bob.setMembershipExpired();
```

This is possibly the shortest explanation I can think of but that is essentially one way to look at object oriented programming.