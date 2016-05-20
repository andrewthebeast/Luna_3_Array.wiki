package luna_3_array.pt2;

import java.util.Scanner;
import static luna_3_array.pt2.Luna_3_ArrayPt2.Playing;
import static luna_3_array.pt2.Luna_3_ArrayPt2.player;

public class Luna_3_ArrayPt2 {
    static String choice;
    static String move;
    //static int player.phealth = 100;
    public static boolean Playing = true;
    
    public static Enemy enemy;
    public static Player player;
    public static Traps traps;
    
    public static void main(String[] args) {
        Story();
        while(Playing){
            Map();
            Movement();
//            Health();
        }
    }
    static void Story(){
        System.out.println("Welcome to a world where the government has taken over.");
        System.out.println("You are told what to do and who you can marry. There are");
        System.out.println("religons and no holidays. You are told to marry a woman ");
        System.out.println("whom you do not love. You do not like the government system");
        System.out.println("you and some friends plan to try to over throw the government.");
        System.out.println("So are you in to raid the capatol.");
        System.out.println("Please enter Yes or No.");
        Scanner compass = new Scanner(System.in);
        choice = compass.nextLine().toLowerCase();
        if(choice.contains("yes")){
            Playing = true;
        }else if(choice.contains("no")){
            Playing = false;
        }
    }
    static void Map(){
        int worldx = 20;
        int worldy = 20;
        char[][] map = new char[worldx][worldy];
        map[player.playerx][player.playery]= 'x';
        map[enemy.enemyx][enemy.enemyy]= 'A';
        map[enemy.enemyx2][enemy.enemyy2]= 'A';
        map[enemy.enemyx3][enemy.enemyy3]= 'A';
        map[enemy.enemyx4][enemy.enemyy4]= 'A';
        map[traps.trapx][traps.trapy] = '^';
        map[traps.trapx2][traps.trapy2] = '^';
        map[traps.trapx3][traps.trapy3] = '^';
        for (int i = 0; i <= map[0].length - 1; i++) {
            for (int j = 0; j <= map[1].length - 1; j++) {
                if (j < map[1].length - 1) {
                    if (i == 0) {
                        System.out.print("▬▬▬");
                    } else if (i == 19) {
                        System.out.print("▬▬▬");
                    } else if (j == 0) {
                        System.out.print("▐");
                    } else if (j == 19) {
                        System.out.print("▐");
                    } else if (map[i][j] != 'x' && map[i][j] != 'A' && map[i][j] != '^') {  
                        System.out.print(" • ");
                    } else {
                        System.out.print(" " + map[i][j] + " ");
                    }
                } else {
                    if (i == 0) {
                        System.out.println("");
                    } else if (i == 19) {
                        System.out.println("");
                    } else if (j == 0) {
                        System.out.println("▐");
                    } else if (j == 19) {
                        System.out.println("▐");
                    } else if (map[i][j] != 'x' && map[i][j] != 'A' ) { //map[i][j] != 'x'
                        System.out.println(" • ");
                    } else {
                        System.out.println(" " + map[i][j] + " ");
                    }
            }
            }
        }
        
    }
    static void Movement(){
        System.out.println("You can move up(N), down(S), left(W), right(E)");
        System.out.println("Health : " + player.phealth);
        Scanner movem = new Scanner(System.in);
        move = movem.nextLine().toLowerCase();
        //move up
        if(move.contains("n")){
            player.playerx--;
        //move down
        }else if (move.contains("s")){
            player.playerx ++;
        //move right
        }else if (move.contains("e")){
            player.playery++;
        //move left
        }else if (move.contains("w")){
            player.playery--;
            }
        checkDamage();
    }
    
    public static void checkDamage(){
         if(player.playerx == enemy.enemyx && player.playery == enemy.enemyy){
                player.phealth -= 10;
                System.out.println("DAMAGE");
            }else if(player.playerx == enemy.enemyx2 && player.playery == enemy.enemyy2){
                player.phealth -= 10;
                System.out.println("DAMAGE");
            }else if(player.playerx == enemy.enemyx3 && player.playery == enemy.enemyy3){
                player.phealth -= 10;
                System.out.println("DAMAGE");
            }else if(player.playerx == enemy.enemyx4 && player.playery == enemy.enemyy4){
                player.phealth -= 10;
                System.out.println("DAMAGE");
            }else if(player.playerx == traps.trapx && player.playery == traps.trapy){
                player.phealth -= 5;
                System.out.println("DAMAGE");
            }else if(player.playerx == traps.trapx2 && player.playery == traps.trapy2){
                player.phealth--;
                System.out.println("DAMAGE");
            }else if(player.playerx == traps.trapx3 && player.playery == traps.trapy3){
                player.phealth -= 5;
                System.out.println("DAMAGE");
            } else { System.out.println("NO DAMAGE");}
            if(player.phealth == 0){
                System.out.println("__   __            _                   \n" +
                                        "\\ \\ / /__  _   _  | |    ___  ___  ___ \n" +
                                        " \\ V / _ \\| | | | | |   / _ \\/ __|/ _ \\\n" +
                                        "  | | (_) | |_| | | |__| (_) \\__ \\  __/\n" +
                                        "  |_|\\___/ \\__,_| |_____\\___/|___/\\___|\n" +
                                        "                                       ");
                Playing = false;
            }
           // if()
}
    public int getID() {
        return 1;
    }
}