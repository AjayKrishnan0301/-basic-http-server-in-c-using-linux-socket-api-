# -basic-http-server-in-c-using-linux-socket-api-
#include <stdio.h>
#include <unistd.h>
#include <sys/socket.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <string.h>
int main()
{
	int sockfd = socket(AF_INET, SOCK_STREAM, 0);
	if(sockfd < 0)
	{
		perror("socket error..\n");
		exit(-1);
	
	
	}

	int yes=1;
	
	// solaris people use this
	// lose the pesky "Address already in use" error message
         setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
	 struct addrinfo hint, *res;
	 hint.ai_family = AF_INET;
	 hint.ai_socktype = SOCK_STREAM;
	 hint.ai_flags = AI_PASSIVE;
	 getaddrinfo(NULL, "8080", &hint, &res);

	int bind_result =  bind(sockfd, res->ai_addr, res->ai_addrlen);
        if (bind_result < 0)
	{
	   perror("Bind error");
           exit(-1);
         }	   


	//listen for incoming connections!
	int listen_result = listen(sockfd, 20);
	if(listen_result < 0)
	{
		perror(" listen error");
		exit(-1);
	}

        struct sockaddr_storage their_addr;
        socklen_t addr_size;
	int new_fd = accept(sockfd, (struct sockaddr *)&their_addr, &addr_size);
       
        int max_len = 1000;
	char received_request[max_len];
	memset(received_request, 0, max_len);
        




	int num_bytes = recv(new_fd, received_request, max_len ,0);
	printf("num_bytes = %d\n", num_bytes);
	perror("Reception error");
         

        if (strncmp(received_request, "GET", 3) == 0)
	{
		printf("Received http get request!\n");

		// we respond to the http get request
		char *status_line = "HTTP/1.1 200 OK\r\n";
	      int send_bytes =	send(new_fd, status_line, strlen(status_line),0);
	      printf("send_bytes = %d\n",send_bytes);

		char *headers = "Content-type: text/html\r\n\r\n"
			"Content-Length: 10\r\n";
		send_bytes = send(new_fd, headers, strlen(headers),0);
		printf("send_bytes = %d\n",send_bytes);

		char *response_body = "<h1>Ajay<h1>\r1\n";
		send_bytes = send(new_fd, response_body, strlen(response_body),0);
		printf("send_bytes = %d\n",send_bytes);
	}
        else {

	  printf("Received non_GET request. Ignoring ...    \n");
	  close(new_fd);
	  close(sockfd);
          exit(-1);	  
	}

	close(new_fd);
	close(sockfd);

   
}
