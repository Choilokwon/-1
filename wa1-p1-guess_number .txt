// guess_number.c
// 주간실습 #1 - 문제 1: 숫자 맞추기 게임
#include <stdio.h>
#include <stdlib.h>  // rand(), srand() 함수를 사용하기 위해 필요합니다.
#include <time.h>    // time() 함수를 사용하기 위해 필요합니다.

/*
 * get_random_secret() - 1~100 사이의 임의의 정수를 반환하는 함수
 */
int get_random_secret() {
    srand(time(NULL));
    return rand() % 100 + 1;
}

int main() {
    int secret = get_random_secret();  // 정답 숫자 (1~100 임의의 수)
    int guess = 0;                     // 사용자가 입력한 숫자
    int max_tries = 5;                 // 최대 시도 횟수

    printf("=== 숫자 맞추기 게임 ===\n");
    printf("1~100 사이의 숫자를 맞춰보세요! (기회: %d번)\n\n", max_tries);

    for (int tries = 1; tries <= max_tries; tries++) {
        printf("[%d/%d] 숫자 입력: ", tries, max_tries);

        // [TODO 1] 사용자로부터 정수를 입력받아 guess에 저장하세요.
        scanf("%d", &guess);

        if (guess == secret) {
            printf("정답! %d번 만에 맞췄습니다!\n", tries);
            return 0;
        } else if (guess < secret) {
            // [TODO 2] guess가 secret보다 작은 조건
            printf("더 큰 숫자를 입력하세요.\n");
        } else {
            printf("더 작은 숫자를 입력하세요.\n");
        }
    }

    // [TODO 3] 기회를 모두 사용한 경우
    printf("기회를 모두 사용했습니다. 정답은 %d였습니다.\n", secret);

    return 0;
}