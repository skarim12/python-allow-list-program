# Updating an IP Allow List with Python

Allow lists control which IP addresses can access restricted information. When someone no longer needs access, their IP address has to be removed. Doing this by hand is slow and easy to get wrong, so in this lab I used Python to read an allow list, remove IP addresses that are no longer approved, and write the updated list back to the file.

**Lab:** Activity: Create another algorithm  
**Tools:** Python, Jupyter Notebook  
**Skills:** File handling, string and list conversion, loops, conditionals, functions, access control

## Step 1: Set up the file and the remove list

First, I assigned the file name `allow_list.txt` to a variable called `import_file`. Then I created `remove_list`, which holds the four IP addresses that are no longer allowed to access restricted information. I printed both variables to confirm they were set correctly.

![Assigning import_file and remove_list](Screenshot%202026-11-04%20at%2011.36.09%E2%80%AFPM.png)

## Step 2: Read the allow list

Next, I opened the file using a `with` statement and the `"r"` parameter, which opens it in read mode. The `with` statement also closes the file automatically. I used `.read()` to store the contents as a string in `ip_addresses` and displayed it.

![Reading the allow list file](Screenshot%202026-11-04%20at%2011.41.16%E2%80%AFPM.png)

## Step 3: Convert the string into a list

`.read()` returns one long string, which makes it hard to remove a single IP address. I used `.split()` to turn the string into a list, then used a `for` loop to print each element on its own line.

![Splitting the string and looping through it](Screenshot%202026-11-04%20at%2011.53.00%E2%80%AFPM.png)

## Step 4: Check each IP address against the remove list

I built a `for` loop with an `if` statement that checks if each `element` is in `remove_list`. If it is, the element gets removed from `ip_addresses`.

None of the four addresses were in the file at this point, so the list came out unchanged. That also hid a mistake in my code. I wrote `ip_addresses = ip_addresses.remove(element)`, but `.remove()` changes the list directly and returns `None`. If there had been a match, my list would have been replaced with `None`. I corrected this in the next step.

![Loop and conditional that check the remove list](Screenshot%202026-11-04%20at%2011.57.11%E2%80%AFPM.png)

## Step 5: Write the updated list back to the file

I corrected the line to `ip_addresses.remove(element)`. After the loop, I used `" ".join()` to convert the list back into a string, since `.write()` needs a string. I then opened the file with the `"w"` parameter to overwrite the old contents, and read it again to check the result. None of the four addresses from `remove_list` appear in the output.

![Rewriting the file and displaying the updated contents](Screenshot%202026-11-05%20at%2012.54.19%E2%80%AFAM.png)

## Step 6: Start the function

Lastly, I defined a function called `update_file` with two parameters, `import_file` and `remove_list`, so the steps can be reused with any file and any list. I called it with a new list of three IP addresses and read the file back.

In this screenshot, the function only covers the first step, which is reading the file. The remove and write steps from Step 5 still had to be added inside it. The addresses in the output also run together because the file had been written without a space between them, which is why the space in `" ".join()` matters.

![Defining and calling the update_file function](Screenshot%202026-11-05%20at%201.22.26%E2%80%AFAM.png)

## Final code

This is the complete function with every step combined:

```python
def update_file(import_file, remove_list):

    # Read the allow list
    with open(import_file, "r") as file:
        ip_addresses = file.read()

    # Convert the string to a list
    ip_addresses = ip_addresses.split()

    # Loop through a copy so removing an element does not skip the next one
    for element in ip_addresses.copy():
        if element in remove_list:
            ip_addresses.remove(element)

    # Convert the list back to a string and rewrite the file
    ip_addresses = " ".join(ip_addresses)

    with open(import_file, "w") as file:
        file.write(ip_addresses)


update_file("allow_list.txt", ["192.168.25.60", "192.168.140.81", "192.168.203.198"])

with open("allow_list.txt", "r") as file:
    print(file.read())
```

The loop goes through `ip_addresses.copy()` because removing items from a list while looping through it can skip the next item. On an allow list, that could leave an unapproved IP address with access.

## Summary

This algorithm reads an allow list, removes the IP addresses that no longer need access, and saves the updated list. Automating this supports the principle of least privilege, because access can be revoked quickly and the same way every time.
