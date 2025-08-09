# mirror-matrix
import java.util.*;
public class Mirror {
    int a[][];
    int b[][];
    int r;
    int c;

    public void accept() {
        Scanner sc = new Scanner(System.in);
        System.out.println("Enter number of rows:");
        r = sc.nextInt();
        System.out.println("Enter number of columns:");
        c = sc.nextInt();
        System.out.println("Enter the array values:");
        a = new int[r][c];
        for (int i = 0; i < r; i++) {
            for (int j = 0; j < c; j++) {
                a[i][j] = sc.nextInt();
            }
        }
    }

    public void arr() {
        b = new int[r][c];
        for (int i = 0; i < r; i++) {
            for (int j = 0; j < c; j++) {
                // Create the mirror image
                b[i][j] = a[i][c - 1 - j];
            }
        }
    }

    public void output() {
         System.out.println("original Output:");
        for (int i = 0; i < r; i++) {
            for (int j = 0; j < c; j++) {
                System.out.print(" " + a[i][j]);
            }
            System.out.println();
        }
        System.out.println("Mirrored Output:");
        for (int i = 0; i < r; i++) {
            for (int j = 0; j < c; j++) {
                System.out.print(" " + b[i][j]);
            }
            System.out.println();
        }
    }

    public static void main(String args[]) {
        Mirror obj = new Mirror();
        obj.accept();
        obj.arr(); // Call arr() to create the mirror image
        obj.output();
    }
}
