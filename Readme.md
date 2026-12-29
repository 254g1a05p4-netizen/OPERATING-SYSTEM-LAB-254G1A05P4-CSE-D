# EXPERIMENT-1A
## UNIX COMMANDS
### Date Commands
![output](date.png)

![output](week1/exp-1/cal.png)

![output](calmonth.png)


![output](who.png)

![output](bc.png)

![output](history.png)

![output](pwd.png)

![output](cd.png)


![output](old.png)

![output](cat.png)


![output](chmod.png)


![output](touch.png)


![output](ls.png)


File name : My_ls.c
#include <stdio.h>
#include <dirent.h>
#include <string.h>
int main(int argc, char *argv[]) {
 const char *path = (argc > 1) ? argv[1] : ".";
 DIR *dir = opendir(path);
 
 if (!dir) {
 perror("ls");
 return 1;
 }
 struct dirent *entry;
 while ((entry = readdir(dir)) != NULL) {
 // Skip hidden files (starting with '.') unless -a is implemented
 if (entry->d_name[0] != '.') {
 printf("%s ", entry->d_name);
 }
 }
 printf("\n");
 closedir(dir);
 return 0;
}

![output](lscommand.png)


File Name : my_cp.c
Source Code :
#include <stdio.h>
#include <fcntl.h>
#include <unistd.h>
#define BUF_SIZE 4096
int main(int argc, char *argv[]) {
 if (argc != 3) {
 fprintf(stderr, "Usage: %s <source> <destination>\n", argv[0]);
 return 1;
 }
 int src = open(argv[1], O_RDONLY);
 if (src < 0) {
 perror("open source");
 return 1;
 }
 int dest = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0644);
 if (dest < 0) {
 perror("open destination");
 close(src);
 return 1;
 } char buffer[BUF_SIZE];
 ssize_t bytes_read;
 while ((bytes_read = read(src, buffer, BUF_SIZE)) > 0) {
 if (write(dest, buffer, bytes_read) != bytes_read) {
 perror("write");
 break;
 }
 }
 close(src);
 close(dest);
 return 0;
}

![output](CP.png)


File Name : my_grep.c
Source code :
#include <stdio.h>
#include <string.h>
#define MAX_LINE 1024
int main(int argc, char *argv[]) {
 if (argc != 3) {
 fprintf(stderr, "Usage: %s <pattern> <filename>\n", argv[0]);
 return 1;
 } FILE *fp = fopen(argv[2], "r");
 if (!fp) {
 perror("fopen");
 return 1;
 }
 char line[MAX_LINE];
 int line_num = 1;
 while (fgets(line, sizeof(line), fp)) {
 if (strstr(line, argv[1]) != NULL) {
 printf("%d: %s", line_num, line);
 }
 line_num++;
 }
 fclose(fp);
 return 0;
}

![output](grep.png)

![output](grep.png)














#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <sys/wait.h>
#include <fcntl.h>
#include <dirent.h>

void print_permissions(mode_t mode) {
    printf((S_ISDIR(mode)) ? "d" : "-");
    printf((mode & S_IRUSR) ? "r" : "-");
    printf((mode & S_IWUSR) ? "w" : "-");
    printf((mode & S_IXUSR) ? "x" : "-");
    printf((mode & S_IRGRP) ? "r" : "-");
    printf((mode & S_IWGRP) ? "w" : "-");
    printf((mode & S_IXGRP) ? "x" : "-");
    printf((mode & S_IROTH) ? "r" : "-");
    printf((mode & S_IWOTH) ? "w" : "-");
    printf((mode & S_IXOTH) ? "x" : "-");
}

void list_directory(const char *path) {
    DIR *dir = opendir(path);
    if (dir == NULL) {
        perror("opendir failed");
        return;
    }
    printf("\nFiles in %s directory:\n", path);
    struct dirent *entry;
    while ((entry = readdir(dir)) != NULL) {
        printf("%s\n", entry->d_name);
    }
    closedir(dir);
}

int main() {
    pid_t pid = fork();
    if (pid < 0) {
        perror("Fork failed");
        exit(1);
    }
    if (pid == 0) {
        printf("Child Process ID: %d\n", getpid());
        printf("Child lists directory contents:\n");
        execlp("/bin/ls", "ls", NULL);
        perror("execlp failed");
        exit(1);
    } else {
        printf("Parent Process ID: %d\n", getpid());
        int status;
        wait(&status);
        if (WIFEXITED(status)) {
            printf("\nChild exited normally with status %d\n", WEXITSTATUS(status));
        }
        struct stat file_info;
        if (stat("example.txt", &file_info) == 0) {
            printf("\nFile exists\n");
            print_permissions(file_info.st_mode);
            printf("\nFile size: %lld bytes\n", (long long)file_info.st_size);
        } else {
            perror("stat failed");
        }
        list_directory("..");
        int fd = open("testfile.txt", O_WRONLY | O_CREAT, 0644);
        if (fd < 0) {
            perror("open failed");
            exit(1);
        }
        char *msg = "Hello, this is a test file!";
        write(fd, msg, strlen(msg));
        close(fd);
        printf("\ntestfile.txt created successfully\n");
        exit(0);
    }
    return 0;
} Program


![output](week-2/1.2.png)


![output](week-2/1.3.png)

![output](week-2/1.4.png)

![output](week-2/1.5.png)

















