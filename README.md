# Even_odd-program
import java.util.Scanner;

public class EvenOddCheck {
    public static void main(String[] args) {
        Scanner s = new Scanner(System.in);
        System.out.println("Enter a number");
        int n = s.nextInt();
        if (n % 2 == 0) {
            System.out.println("this  is even");
        } else {
            System.out.println("this number is odd");
        }
    }
}
