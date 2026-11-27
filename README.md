import java.util.Scanner;

public class StudentGrades {

    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        String[] names = new String[5];
        int[][] grades = new int[5][3];
        String[] subjects = {"Math", "Science", "English"};

        for (int i = 0; i < 5; i++) {
            System.out.print("Enter name of student " + (i + 1) + ": ");
            names[i] = input.nextLine();

            for (int j = 0; j < 3; j++) {
                System.out.print("Enter " + subjects[j] + " grade for " + names[i] + ": ");
                int grade = input.nextInt();

                // Keep asking until the grade is between 0 and 100
                while (grade < 0 || grade > 100) {
                    System.out.println("Invalid grade.");
                    System.out.print("Enter " + subjects[j] + " grade for " + names[i] + ": ");
                    grade = input.nextInt();
                }
                grades[i][j] = grade;
            }
            input.nextLine();
        }

        int choice;
        do {
            System.out.println();
            System.out.println("===== MAIN MENU =====");
            System.out.println("1. Show All Students names");
            System.out.println("2. Show all Students grades in each subject");
            System.out.println("3. Search Student by name");
            System.out.println("4. Count Passed Students");
            System.out.println("5. Show average of each subject (Bonus)");
            System.out.println("6. Show highest grade in each subject (Bonus)");
            System.out.println("0. Exit");
            System.out.print("Enter your choice: ");
            choice = input.nextInt();
            input.nextLine(); // clear the Enter key

            switch (choice) {
                case 1:
                    System.out.println("Students names:");
                    for (int i = 0; i < 5; i++) {
                        System.out.println((i + 1) + ". " + names[i]);
                    }
                    break;

                case 2:
                    for (int i = 0; i < 5; i++) {
                        System.out.println(names[i] + ":");
                        for (int j = 0; j < 3; j++) {
                            System.out.println("   " + subjects[j] + ": " + grades[i][j]
                                    + " (" + getLetter(grades[i][j]) + ")");
                        }
                    }
                    break;

                case 3:
                    System.out.print("Enter the student name: ");
                    String searchName = input.nextLine();
                    boolean found = false;

                    for (int i = 0; i < 5; i++) {
                        if (names[i].equalsIgnoreCase(searchName)) {
                            found = true;
                            System.out.println("Student found: " + names[i]);
                            for (int j = 0; j < 3; j++) {
                                System.out.println("   " + subjects[j] + ": " + grades[i][j]
                                        + " (" + getLetter(grades[i][j]) + ")");
                            }
                        }
                    }
                    if (!found) {
                        System.out.println("Student not found.");
                    }
                    break;

                case 4:
                    // A student passes if their average is 50 or more
                    int passedCount = 0;
                    for (int i = 0; i < 5; i++) {
                        int sum = grades[i][0] + grades[i][1] + grades[i][2];
                        double average = sum / 3.0;
                        if (average >= 50) {
                            passedCount++;
                        }
                    }
                    System.out.println("Number of passed students: " + passedCount);
                    break;

                case 5:
                    for (int j = 0; j < 3; j++) {
                        int sum = 0;
                        for (int i = 0; i < 5; i++) {
                            sum += grades[i][j];
                        }
                        double average = sum / 5.0;
                        System.out.println(subjects[j] + " average: " + average);
                    }
                    break;

                case 6:
                    for (int j = 0; j < 3; j++) {
                        int highest = grades[0][j];
                        for (int i = 1; i < 5; i++) {
                            if (grades[i][j] > highest) {
                                highest = grades[i][j];
                            }
                        }
                        System.out.println(subjects[j] + " highest grade: " + highest);
                    }
                    break;

                case 0:
                    System.out.println("Goodbye!");
                    break;

                default:
                    System.out.println("Invalid choice, try again.");
            }

        } while (choice != 0);

        input.close();
    }

    // Bonus: turns a number grade into a letter grade
    public static String getLetter(int grade) {
        if (grade >= 85) {
            return "A";
        } else if (grade >= 75) {
            return "B";
        } else if (grade >= 65) {
            return "C";
        } else if (grade >= 50) {
            return "D";
        } else {
            return "F";
        }
    }
}
