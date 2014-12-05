
```C
#include <stdio.h>
#include <conio.h>

typedef enum{
	IDLE,
	WALK,
}state;

typedef enum{
	CMD_STAND = 'd',
	CMD_SIT   = 't',
	CMD_WALK  = 'k',
	CMD_FORWARD = 'f',
	CMD_BACKWARD = 'b',
	CMD_LEFT = 'l',
	CMD_RIGHT = 'r',
	CMD_STOP = 's'
}cmd_e;

int main(void) {
	state currentState = IDLE;
	for(;;){
        switch(currentState){
		case IDLE:
			switch( getch() ){
			case CMD_STAND:
				printf("standing...");
				// stand
				printf("done.\n");
				break;
			case CMD_SIT:
				printf("sitting...");
				// sit
				printf("done.\n");
				break;
			case CMD_WALK:
				printf("start walking...\n");
				// walk
				currentState = WALK;
				break;
			default:
				// 空指令
				break;
			}
			break;
		case WALK:
			switch( getch() ){
			case CMD_FORWARD:
				printf("switch direction to forward.\n");
				break;
			case CMD_BACKWARD:
				printf("switch direction to backward.\n");
				break;
			case CMD_LEFT:
				printf("switch direction to left.\n");
				break;
			case CMD_RIGHT:
				printf("switch direction to right.\n");
				break;
			case CMD_STOP:
				printf("stop walking...\n");
				// stop walking
				currentState = IDLE;
				break;
			default:
				// 空指令
				break;
			}
			break;
        }
        // 打印当前状态信息
        printf("CurrentState: %s\n" , (currentState == IDLE)? "IDLE":"WALK");
    }
    return 0;
}
```