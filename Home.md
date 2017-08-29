#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include <sys/types.h>          /* See NOTES */
#include <sys/socket.h>
#include <netinet/in.h>
#include <netinet/ip.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <sqlite3.h>
typedef struct{
    char id[20];
    char pwd[128];
    char data[512];
    int type;
}MSG;

int client_init(char *ip,char *port);
int do_register(int socketfd);
int do_login(int socketfd);
int do_search(int socketfd,MSG msg);
int do_history(int socketfd,MSG msg);
int do_next(int socketfd,MSG msg);


int do_register(int socketfd)
{
    char buf[100];
    MSG msg;
    memset(&msg, 0, sizeof(msg));
    msg.type=1;
    printf("注册账号：");
    scanf("%s",msg.id);
    getchar();
    printf("注册密码：");
    scanf("%s",msg.pwd);
    getchar();
  //  printf("msg.type = %d\n",msg.type);
    write(socketfd, &msg, sizeof(msg));
    read(socketfd,&msg,sizeof(msg));
    if (msg.type == 0 ){
        printf("注册失败！\n");
        printf("用户名已经存在,请重新输入\n");
    }
    else{
        printf("注册成功\n");
    }
    return 0;
}
int do_login(int socketfd)
{
    char sql[100];
    MSG msg;
    msg.type = 2;
    printf("登录账号：");
    scanf("%s",msg.id);
    getchar();
    printf("登录密码：");
    scanf("%s",msg.pwd);
    getchar();
    write(socketfd,&msg,sizeof(msg));
    read(socketfd,&msg,sizeof(msg));
    if (msg.type == 0 ){
        printf("登录失败！\n");
        printf("密码错误,请重新登录\n");
    }
    else{
        printf("登录成功\n");
        do_next(socketfd,msg);
    }
    return 0;
}
int do_search(int socketfd,MSG msg)
{
    while(1){
    while(1){
        char buf[128];
        printf("=======================\n");
        printf("===                ====\n");
        printf("===   退出:.quit   ====\n");
        printf("===                ====\n");
        printf("=======================\n");
       // memset(msg.pwd, 0 ,sizeof(512));
        msg.type = 3;
        printf("请输入单词：");
        memset(buf,0,sizeof(buf));
        scanf("%s",buf);
        getchar();
        strcpy(msg.pwd,buf);

        if(!strcmp(buf,".quit")){
            break;
        } 
        write(socketfd,&msg,sizeof(msg));
        read(socketfd,&msg,sizeof(msg));
        printf("结果：%s\n",msg.data);
     }  
    int c;
    printf("================================\n");
    printf("====        英英词典        ====\n");
    printf("================================\n");
    printf("================================\n");
    printf("====                        ====\n");
    printf("====        查询界面        ====\n");
    printf("====                        ====\n");
    printf("================================\n");
    printf("====                        ====\n");
    printf("====  1.查询 2.历史 3.上级  ====\n");
    printf("====                        ====\n");
    printf("================================\n");
    printf("input:");
        scanf("%d",&c);
        getchar();
            switch (c){
                case 1:
                do_search(socketfd,msg);
                break;
                case 2:
                do_history(socketfd,msg);
                break;
                case 3:
                return -1;
                default:
                break;
            }
    }
    return 0;
}
int do_history(int socketfd,MSG msg)
{
    int line;
    int i;
    int ret;
    msg.type=4;
    write(socketfd,&msg,sizeof(msg));
    
    read(socketfd,&line,sizeof(int));
    printf("%d\n",line);
    printf("==============================\n");
    printf("历史记录：\n");
    for(i=0;i<line;i++){
        ret = read(socketfd,&msg,sizeof(msg));
        if (ret == 0)
        {
            break;
        }
        printf("result: %s\n",msg.data);
    }

    return 0;

}
int do_next(int socketfd,MSG msg)
{
    int c;
    printf("================================\n");
    printf("====        英英词典        ====\n");
    printf("================================\n");
    printf("================================\n");
    printf("====                        ====\n");
    printf("====        查询界面        ====\n");
    printf("====                        ====\n");
    printf("================================\n");
    printf("====                        ====\n");
    printf("====  1.查询 2.历史 3.上级  ====\n");
    printf("====                        ====\n");
    printf("================================\n");
    printf("ipnut:"); 
        scanf("%d",&c);
        getchar();
            switch (c){
                case 1:
                do_search(socketfd,msg);
                break;
                case 2:
                do_history(socketfd,msg);
                break;
                case 3:
                return -1;
                default:
                break;
            }
    return 0;
}
int client_init(char *ip,char *port)
{
    int ret;
    char buf[256];
    int socketfd;
    int connectfd;
    struct sockaddr_in srvaddr;

    /* 1. 创建客户端（创建一socket套接字）；socket */
    socketfd = socket(AF_INET, SOCK_STREAM, 0);
    if (socketfd == -1) {
        perror("client->socket");
        return -1;
    }
    printf("create sockfd = %d success !!\n", socketfd);

    /* 2. 向服务器请求连接，并且建立连接；	connect */
    memset(&srvaddr, 0, sizeof(struct sockaddr));
    srvaddr.sin_family = AF_INET;
    srvaddr.sin_port = htons(atoi(port));
    srvaddr.sin_addr.s_addr = inet_addr(ip);
    ret = connect(socketfd, (const struct sockaddr *)&srvaddr, sizeof(struct sockaddr));
    if(ret == -1) {
        perror("client->connect");
        return -1;
    }
    printf("connect success !!!\n");
    return socketfd;
}
int main()
{
    int socketfd;
    int connectfd;
    socketfd = client_init("0.0.0.0","8888");
    if (socketfd == -1) {
        perror("client->socket");
        return -1;
    }
    int ret;    
    char buf[256];
    MSG msg;

    int c;
    while(1){
        printf("================================\n");
        printf("====    欢迎进入英英词典    ====\n");
        printf("================================\n");
        printf("================================\n");
        printf("====                        ====\n");
        printf("====        注册登录        ====\n");
        printf("====                        ====\n");
        printf("================================\n");
        printf("====  1.注册 2.登录 3.退出  ====\n");
        printf("================================\n");
        printf("iput:");
        scanf("%d",&c);
        switch (c){
            case 1:
            do_register(socketfd);
            break;
            case 2:
            do_login(socketfd);
            // printf("ret == = %d\n",ret);
            break;
            case 3:
            return -1;
            break;
            default:
            break;
        }
    }       
            /* 6. 关闭	close; */
    return 0;
}
