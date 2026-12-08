# Linux-IPC--Pipes
Linux-IPC-Pipes


# Ex03-Linux IPC - Pipes

# AIM:
To write a C program that illustrate communication between two process using unnamed and named pipes

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - pipe(), fifo()

### Step 3:

Testing the C Program for the desired output. 

# PROGRAM:

## C Program that illustrate communication between two process using unnamed pipes using Linux API system calls
```
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/file.h>

int main(int argc, char *argv[])
{
    int fd;

    if (argc < 2) {
        printf("Usage: %s filename\n", argv[0]);
        return 1;
    }

    printf("Opening %s\n", argv[1]);

    fd = open(argv[1], O_RDONLY);

    if (fd < 0) {
        perror("Error opening file");
        return 1;
    }

    if (flock(fd, LOCK_SH) == -1) {
        perror("Lock failed");
        close(fd);
        return 1;
    }

    printf("Acquired shared lock using flock\n");

    flock(fd, LOCK_UN);
    close(fd);

    return 0;
}
```




## OUTPUT
![alt text](image-1.png)

## C Program that illustrate communication between two process using named pipes using Linux API system calls

```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <sys/wait.h>

int main()
{
    int fd;
    char buffer[100];

    mkfifo("myfifo", 0666);

    if (fork() == 0)
    {
        fd = open("myfifo", O_WRONLY);
        write(fd, "hello world", 11);
        close(fd);
        exit(0);
    }
    else
    {
        fd = open("myfifo", O_RDONLY);
        int n = read(fd, buffer, sizeof(buffer));
        buffer[n] = '\0';

        printf("%s\n", buffer);

        close(fd);
        wait(NULL);
        unlink("myfifo");
    }

    return 0;
}
```


## OUTPUT

![alt text](image.png)

# RESULT:
The program is executed successfully.
