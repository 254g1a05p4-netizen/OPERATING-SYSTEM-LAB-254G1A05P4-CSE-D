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



#include <stdio.h>

struct Process {
    int pid;
    int burst_time;
    int arrival_time;
    int priority;
};

void calculate_avg_times(int wait_time[], int turnaround_time[], int n) {
    float total_wt = 0, total_tat = 0;
    for (int i = 0; i < n; i++) {
        total_wt += wait_time[i];
        total_tat += turnaround_time[i];
    }
    printf("\nTotal Waiting Time: %.2f", total_wt);
    printf("\nTotal Turnaround Time: %.2f", total_tat);
    printf("\nAverage Waiting Time: %.2f", total_wt / n);
    printf("\nAverage Turnaround Time: %.2f\n", total_tat / n);
}

void fcfs(struct Process p[], int n) {
    int wait_time[n], turnaround_time[n], completion_time[n];
    
    completion_time[0] = p[0].arrival_time + p[0].burst_time;
    wait_time[0] = 0;
    turnaround_time[0] = completion_time[0] - p[0].arrival_time;
    
    for (int i = 1; i < n; i++) {
        completion_time[i] = completion_time[i - 1] + p[i].burst_time;
        wait_time[i] = completion_time[i - 1] - p[i].arrival_time;
        turnaround_time[i] = wait_time[i] + p[i].burst_time;
    }
    
    
    printf("PID\tBT\tAT\tWT\tTAT\n");
    for (int i = 0; i < n; i++) {
        printf("%d\t%d\t%d\t%d\t%d\n", p[i].pid, p[i].burst_time, p[i].arrival_time, wait_time[i], turnaround_time[i]);
    }
    calculate_avg_times(wait_time, turnaround_time, n);
}

void sjf(struct Process p[], int n) {
    struct Process temp;
    int wait_time[n], turnaround_time[n], completion_time[n];
    
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (p[i].burst_time > p[j].burst_time) {
                temp = p[i];
                p[i] = p[j];
                p[j] = temp;
            }
        }
    }
    
    completion_time[0] = p[0].arrival_time + p[0].burst_time;
    wait_time[0] = 0;
    turnaround_time[0] = completion_time[0] - p[0].arrival_time;
    
    for (int i = 1; i < n; i++) {
        completion_time[i] = completion_time[i - 1] + p[i].burst_time;
        wait_time[i] = completion_time[i - 1] - p[i].arrival_time;
        turnaround_time[i] = wait_time[i] + p[i].burst_time;
    }
    
    printf("\nSJF Scheduling\n");
    printf("PID\tBT\tAT\tWT\tTAT\n");
    for (int i = 0; i < n; i++) {
        printf("%d\t%d\t%d\t%d\t%d\n", p[i].pid, p[i].burst_time, p[i].arrival_time, wait_time[i], turnaround_time[i]);
    }
    calculate_avg_times(wait_time, turnaround_time, n);
}

void priority_scheduling(struct Process p[], int n) {
    struct Process temp;
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (p[i].priority > p[j].priority) {
                temp = p[i];
                p[i] = p[j];
                p[j] = temp;
            }
        }
    }
    fcfs(p, n);
}

void round_robin(struct Process p[], int n, int quantum) {
    int remaining_bt[n], wait_time[n], turnaround_time[n], completion_time[n];
    for (int i = 0; i < n; i++) remaining_bt[i] = p[i].burst_time;
    int time = 0, done;
    
    printf("\nRound Robin Scheduling\n");
    printf("PID\tWT\tTAT\n");
    
    do {
        done = 1;
        for (int i = 0; i < n; i++) {
            if (remaining_bt[i] > 0) {
                done = 0;
                if (remaining_bt[i] > quantum) {
                    time += quantum;
                    remaining_bt[i] -= quantum;
                } else {
                    time += remaining_bt[i];
                    wait_time[i] = time - p[i].arrival_time - p[i].burst_time;
                    turnaround_time[i] = time - p[i].arrival_time;
                    printf("%d\t%d\t%d\n", p[i].pid, wait_time[i], turnaround_time[i]);
                    remaining_bt[i] = 0;
                }
            }
        }
    } while (!done);
    calculate_avg_times(wait_time, turnaround_time, n);
}

int main() {
    int n;
    printf("Enter number of processes: ");
    scanf("%d", &n);
    struct Process p[n];
    
    for (int i = 0; i < n; i++) {
        printf("Enter PID, Burst Time, Arrival Time, and Priority for Process %d: ", i + 1);
        scanf("%d %d %d %d", &p[i].pid, &p[i].burst_time, &p[i].arrival_time, &p[i].priority);
    }
    
    int choice, quantum;
    do {
        printf("Choose Scheduling Algorithm:\n1. FCFS\n2. SJF\n3. Priority\n4. Round Robin\n5. Exit\n");
        scanf("%d", &choice);
        
        switch (choice) {
            case 1:
		printf("\nFCFS Scheduling\n");
                fcfs(p, n);
                break;
            case 2:
                sjf(p, n);
                break;
            case 3:
		printf("\nPriority Sheduling \n");
                priority_scheduling(p, n);
                break;
            case 4:
                printf("Enter time quantum: ");
                scanf("%d", &quantum);
                round_robin(p, n, quantum);
                break;
            case 5:
                printf("Exiting program...\n");
                break;
            default:
                printf("Invalid choice\n");
        }
    } while (choice != 5);
    
    return 0;
}


![output](week3/3.1a.png)
![output](week3/3.2a.png)

![output](week3/3.3a.png)

![output](week3/3.4d.png)



















