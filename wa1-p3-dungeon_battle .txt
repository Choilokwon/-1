// dungeon_battle.c
// 주간실습 #1 - 문제 3: 던전 배틀
#include <stdio.h>
#include <stdlib.h>  // rand(), srand() 함수를 사용하기 위해 필요합니다.
#include <time.h>    // time() 함수를 사용하기 위해 필요합니다.

int get_random_damage(int min, int max) {
    return rand() % (max - min + 1) + min;
}

int main() {
    srand(time(NULL));  // 프로그램 시작 시 한 번만 호출 (수정하지 마세요)

    int player_hp = 20;       // 플레이어 HP (몬스터 전투 내내 유지됩니다)
    int monster_hp;           // 현재 몬스터 HP
    int monster_dmg_min;      // 현재 몬스터 최소 데미지
    int monster_dmg_max;      // 현재 몬스터 최대 데미지
    int choice;               // 플레이어 선택 (1.공격 / 2.방어)

    printf("=== 던전에 입장합니다! (몬스터 3마리) ===\n");
    printf("플레이어 HP: %d\n", player_hp);

    // 외부 for: 몬스터 3마리를 순서대로 상대합니다.
    for (int i = 1; i <= 3; i++) {

        // 몬스터별 스탯 설정 (수정하지 마세요)
        switch (i) {
            case 1:
                printf("\n=============================\n");
                printf("[%d/3] 슬라임 출현! (HP: 8)\n", i);
                monster_hp = 8;
                monster_dmg_min = 1;
                monster_dmg_max = 3;
                break;
            case 2:
                printf("\n=============================\n");
                printf("[%d/3] 고블린 출현! (HP: 12)\n", i);
                monster_hp = 12;
                monster_dmg_min = 2;
                monster_dmg_max = 4;
                break;
            case 3:
                printf("\n=============================\n");
                printf("[%d/3] 드래곤 출현! (HP: 20) ★보스★\n", i);
                monster_hp = 20;
                monster_dmg_min = 3;
                monster_dmg_max = 6;
                break;
        }

        // [TODO 1]
        while (monster_hp > 0 && player_hp > 0) {

            printf("\n[내 HP: %d] [몬스터 HP: %d]\n", player_hp, monster_hp);
            printf("1.공격  2.방어: ");
            scanf("%d", &choice);

            // 플레이어의 이번 턴 공격력 계산 (3~7 사이의 임의의 값)
            int player_dmg = get_random_damage(3, 7);

            if (choice == 1) {  // 공격
                // [TODO 2]
                monster_hp -= player_dmg;

                if (monster_hp < 0) monster_hp = 0;
                printf("내가 %d 데미지! 몬스터 HP: %d\n", player_dmg, monster_hp);
            } else if (choice == 2) {  // 방어
                printf("방어 태세! 이번 턴 받는 피해가 절반으로 줄어듭니다.\n");
            } else {
                printf("잘못된 입력입니다. 공격으로 처리합니다.\n");
                monster_hp -= player_dmg;
                if (monster_hp < 0) monster_hp = 0;
                printf("내가 %d 데미지! 몬스터 HP: %d\n", player_dmg, monster_hp);
            }

            // 몬스터 반격 (몬스터가 살아있을 때만)
            if (monster_hp > 0) {
                int monster_dmg = get_random_damage(monster_dmg_min, monster_dmg_max);
                if (choice == 2) {
                    monster_dmg /= 2;
                    if (monster_dmg < 1) monster_dmg = 1;
                }
                // [TODO 3]
                player_hp -= monster_dmg;

                if (player_hp < 0) player_hp = 0;
                printf("몬스터가 %d 데미지! 내 HP: %d\n", monster_dmg, player_hp);
            }

            // [TODO 4]
            if (player_hp <= 0) {
                printf("\n*** 게임 오버! %d번째 몬스터에게 쓰러졌습니다... ***\n", i);
                return 0;
            }
        }

        printf("몬스터를 처치했습니다! (남은 HP: %d)\n", player_hp);
    }

    printf("\n=============================\n");
    printf("=== 던전 클리어! 최종 HP: %d/%d ===\n", player_hp, 20);

    return 0;
}