/*TCP服务器IO多路复用*/

#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netinet/ip.h>
#include <arpa/inet.h>
#include <sys/epoll.h>
#include <unistd.h>
#include <sqlite3.h>
#include <time.h>
typedef struct{
    char id[20];
    char pwd[128];
    char data[512];
    int type;
}MSG;

int do_register(int socketfd, MSG msg, sqlite3 *db)
{

    int ret;
    char sql[100];
    char **result;
    char *errmsg;
    int row;
    int column;
    sprintf(sql, "select * from mydb where  id = '%s' and data = '%s'",msg.id,msg.pwd);
    
    ret = sqlite3_get_table(db, sql, &result, &row, &column, &errmsg);
    if (ret != SQLITE_OK) {
        fprintf(stderr, "select fail : %s\n", errmsg);
        return -1;
    }
    if(row != 0){               //用户名已存在，判断，回传0，注册失败
        msg.type = 0;
        write(socketfd,&msg,sizeof(msg)); 
    }
    else{                     //用户名不存在，插入表中，回传1,表示注册成功
    sprintf(sql,"insert into mydb values('%s', '%s')",msg.id,msg.pwd);
    sqlite3_exec(db,sql,NULL,NULL,&errmsg);
    msg.type = 1;
    write(socketfd,&msg,sizeof(msg));
    }
    return 0;
}
int do_login(int socketfd,MSG msg,sqlite3 *db)
{
    int ret;
    int row;
    int column;
    char sql[100];
    char **result;
    char *errmsg;
    sprintf(sql, "select * from mydb where id = '%s' and data = '%s' ",msg.id,msg.pwd);
    ret = sqlite3_get_table(db, sql, &result, &row, &column, &errmsg);
    if (ret != SQLITE_OK) {
        fprintf(stderr, "select fail : %s\n", errmsg);
        return -1;
    }
    if(row != 0){
        printf("success\n");   //登录成功
        msg.type = 1;
        write(socketfd,&msg,sizeof(msg)); //回传1到客户端，表示登录成功
    }
    else{
        msg.type = 0;
        write(socketfd,&msg,sizeof(msg)); //回传0到客户端，表示登录失败
    }
    return 0;
}

int do_search(int socketfd,MSG msg,sqlite3 *db)   //查询
{
    int len;
    FILE *fp;
    int cout;
    char sql[100];
    char *p;
    char *errmsg;
    char line[128];
    char word[512];
    char historytime[512];
    fp = fopen("dict.txt","r"); //打开词典
    if (fp ==NULL){
        perror("fopen");
        return -1;
    }
    strcpy(word,msg.pwd);
    len = strlen(word);
        time_t timep;
        struct tm *q;
        time(&timep);
        q = localtime(&timep);
        sprintf(msg.data,"%d-%d-%d  %d:%d:%d\n",(1900+q->tm_year),(1+q->tm_mon),q->tm_mday,q->tm_hour,q->tm_min,q->tm_sec);       //将时间转成字符串
    sprintf(sql,"insert into history values('%s','%s','%s')",msg.id,msg.pwd,msg.data);//将账号、单词、时间插入表中
    sqlite3_exec(db,sql,NULL,NULL,&errmsg);
    while (NULL!=fgets(line,sizeof(line),fp)){
        cout = strncmp(word,line,len);
        if(cout > 0){ 
            continue;
        }
        if(cout < 0 ||line[len]!=' ')
        {
            continue;
        }
        p = line + len;
        while(*p==' ')
        p++;
        strcpy(msg.data,p);
        write(socketfd,&msg,sizeof(msg));  //将查到的单词信息回传客户端
        fclose(fp);
        return 0;
    }
    fclose(fp);
    sprintf(msg.data,"No Such this word!\n");
    write(socketfd,&msg,sizeof(msg));    //回传未查到信息

    return 0;
}
int do_history(int socketfd,MSG msg,sqlite3 *db)  //历史记录
{
    int ret;
    int i;
    char sql[100];
    char **result;
    int  row;
    int  column;
    char *errmsg;

    sprintf(sql, "select * from history where id = '%s'",msg.id);  //查寻与登录账号匹配的表；
    ret = sqlite3_get_table(db, sql, &result, &row, &column, &errmsg);
    if (ret != SQLITE_OK) {
        fprintf(stderr, "select fail : %s\n", errmsg);
        return -1;
    }
    write(socketfd,&row,sizeof(int));
    for(i=1;i<=row;i++){
        memset(&msg,0,sizeof(msg));
        sprintf(msg.data,"%s, %s, %s",*(result+i*3),*(result+i*3+1),*(result+i*3+2));//或取表数据
        write(socketfd,&msg,sizeof(msg));   //回传历史记录
    }
}
int server_init(char *ip,char *port)   //服务器初始化
{
	int socketfd;
	int ret;
	socklen_t addrlen;
	int connectfd;
	pid_t pid;
	char buf[256];
	struct sockaddr_in srvaddr;
	struct sockaddr_in cltaddr;

	socketfd = socket(AF_INET, SOCK_STREAM, 0);
	if (socketfd == -1) {
		perror("server->socket");
		return -1;
	}
	printf("create socketfd = %d success\n", socketfd);

	int opt = 1;
	setsockopt(socketfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

	memset(&srvaddr, 0, sizeof(struct sockaddr_in));
	srvaddr.sin_family = AF_INET;
	srvaddr.sin_port = htons(atoi(port));
	srvaddr.sin_addr.s_addr = inet_addr(ip);
	ret = bind(socketfd, (const struct sockaddr *)&srvaddr, sizeof(srvaddr));

	printf("port : %d\n", ntohs(srvaddr.sin_port));
	if (ret == -1) {
		perror("server->bind");
		return -1;
	}
	printf("bind success !\n");	

	ret = listen(socketfd, 1024);
	if (ret == -1) {
		perror("server->listen");
		return -1;
	}
	printf("listen success !\n");
    return socketfd;
}
int client_process(int connectfd)   //处理函数
{
    sqlite3 *db;
    int ret;
    char sql[100];
    char **result;
    char *errmsg;
    int row;
    int column;
    MSG msg;
    ret = sqlite3_open("access.db",&db);
	read(connectfd, &msg, sizeof(msg));
    switch (msg.type){
        case 1:
        do_register(connectfd,msg,db);
        break;
        case 2:
        do_login(connectfd,msg,db);
        break;
        case 3:
        do_search(connectfd,msg,db);
        break;
        case 4:
        do_history(connectfd,msg,db);
        break;
    }
	return 0;
}
int main(int argc, char *argv[])
{
	int socketfd;
	int ret;
	socklen_t addrlen;
	int connectfd;
	pid_t pid;
	char buf[256];
	struct sockaddr_in srvaddr;
	struct sockaddr_in cltaddr;
while(1){

    socketfd = server_init("0.0.0.0","8888");
    printf("socketfd = %d\n",socketfd);

	/* 创建集合；*/
	int epfd;
	int i;
	int fd;

	epfd = epoll_create(1024);
	if (epfd == -1) {
		perror("epoll_create");
		return -1;
	}
	printf("epfd = %d\n", epfd);
	/* 添加所需要处理的事件和文件描述符 */
	struct epoll_event event;
	event.events = EPOLLIN;
	event.data.fd = socketfd;
	ret = epoll_ctl(epfd, EPOLL_CTL_ADD, socketfd, &event);

	if (ret == -1) {
        perror("epoll_ctl->EPOLL_CTL_ADD");
		return -1;
	}

	struct epoll_event events[1024];
	while(1) {
		ret = epoll_wait(epfd, events, 1024, 5000);
		if (ret == -1) {
			perror("poll");
			return -1;
		} else if (ret == 0) {
			printf("timeout\n");
			continue;
		}

		/* 轮循 */
		for (i = 0; i < ret; i++) {
			/* 判断是什么事件  */
			if (EPOLLIN == events[i].events) {
				fd = events[i].data.fd;
				/* 如果是监听套接字listenfd，则建立连接 */
				if (fd == socketfd) {
					memset(&cltaddr, 0, sizeof(cltaddr));
					addrlen = sizeof(socklen_t);
					connectfd= accept(socketfd, (struct sockaddr *)&cltaddr, &addrlen);
					if (connectfd == -1) {
						perror("accept");
						return -1;
					}

					printf("connfd = %d\n", connectfd);
					event.events = EPOLLIN;
					event.data.fd = connectfd;
					ret = epoll_ctl(epfd, EPOLL_CTL_ADD, connectfd, &event);
					if (ret == -1) {
						perror("epoll_ctl->EPOLL_CTL_ADD");
						return -1;
					}
				} else {
					ret = client_process(fd);
					if (ret == -1) {
						ret = epoll_ctl(epfd, EPOLL_CTL_DEL, fd, &event);
						if (ret == -1) {
							perror("epoll_ctl->EPOLL_CTL_DEL");
							return -1;
						}
						close(fd);
					}
				}
			}
		}
	}

	close(epfd);
	close(socketfd);
    }
	return 0;
}
