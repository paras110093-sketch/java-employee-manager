import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

/**
 * Employee Manager - a console application to store employee records.
 * Data is saved in employees.csv so it stays after the program closes.
 *
 * Compile: javac EmployeeManager.java
 * Run:     java EmployeeManager
 */
public class EmployeeManager {

    // One employee record.
    static class Employee {
        int id;
        String name;
        String department;
        double salary;

        Employee(int id, String name, String department, double salary) {
            this.id = id;
            this.name = name;
            this.department = department;
            this.salary = salary;
        }

        String toCsv() {
            return id + "," + name + "," + department + "," + salary;
        }

        static Employee fromCsv(String line) {
            String[] p = line.split(",");
            return new Employee(Integer.parseInt(p[0]), p[1], p[2], Double.parseDouble(p[3]));
        }

        @Override
        public String toString() {
            return String.format("%-4d %-18s %-14s %10.2f", id, name, department, salary);
        }
    }

    private static final Path FILE = Paths.get("employees.csv");
    private final List<Employee> employees = new ArrayList<>();
    private final Scanner in = new Scanner(System.in);

    private void load() {
        if (!Files.exists(FILE)) return;
        try {
            for (String line : Files.readAllLines(FILE)) {
                if (!line.isBlank()) employees.add(Employee.fromCsv(line));
            }
        } catch (IOException | RuntimeException e) {
            System.out.println("Could not read " + FILE + ": " + e.getMessage());
        }
    }

    private void save() {
        List<String> lines = new ArrayList<>();
        for (Employee e : employees) lines.add(e.toCsv());
        try {
            Files.write(FILE, lines);
        } catch (IOException e) {
            System.out.println("Could not save data: " + e.getMessage());
        }
    }

    private int nextId() {
        int max = 0;
        for (Employee e : employees) max = Math.max(max, e.id);
        return max + 1;
    }

    private void addEmployee() {
        System.out.print("Name: ");
        String name = in.nextLine().trim().replace(",", " ");
        System.out.print("Department: ");
        String dept = in.nextLine().trim().replace(",", " ");
        System.out.print("Salary: ");
        try {
            double salary = Double.parseDouble(in.nextLine().trim());
            if (name.isEmpty() || dept.isEmpty() || salary < 0) {
                System.out.println("Please enter valid details.");
                return;
            }
            employees.add(new Employee(nextId(), name, dept, salary));
            save();
            System.out.println("Employee added.");
        } catch (NumberFormatException e) {
            System.out.println("Salary must be a number.");
        }
    }

    private void showAll(List<Employee> list) {
        if (list.isEmpty()) {
            System.out.println("No employees found.");
            return;
        }
        System.out.printf("%-4s %-18s %-14s %10s%n", "ID", "Name", "Department", "Salary");
        for (Employee e : list) System.out.println(e);
    }

    private void search() {
        System.out.print("Search by name or department: ");
        String q = in.nextLine().trim().toLowerCase();
        List<Employee> found = new ArrayList<>();
        for (Employee e : employees) {
            if (e.name.toLowerCase().contains(q) || e.department.toLowerCase().contains(q)) found.add(e);
        }
        showAll(found);
    }

    private void delete() {
        System.out.print("Employee ID to delete: ");
        try {
            int id = Integer.parseInt(in.nextLine().trim());
            if (employees.removeIf(e -> e.id == id)) {
                save();
                System.out.println("Deleted.");
            } else {
                System.out.println("No employee with that ID.");
            }
        } catch (NumberFormatException e) {
            System.out.println("Enter a valid ID.");
        }
    }

    private void report() {
        if (employees.isEmpty()) {
            System.out.println("No data yet.");
            return;
        }
        double total = 0, highest = 0;
        for (Employee e : employees) {
            total += e.salary;
            highest = Math.max(highest, e.salary);
        }
        System.out.println("Total employees: " + employees.size());
        System.out.printf("Average salary: %.2f%n", total / employees.size());
        System.out.printf("Highest salary: %.2f%n", highest);
    }

    private void run() {
        load();
        while (true) {
            System.out.println("\n=== Employee Manager ===");
            System.out.println("1. Add employee\n2. Show all\n3. Search\n4. Delete\n5. Salary report\n0. Exit");
            System.out.print("Choose: ");
            String choice = in.hasNextLine() ? in.nextLine().trim() : "0";
            switch (choice) {
                case "1": addEmployee(); break;
                case "2": showAll(employees); break;
                case "3": search(); break;
                case "4": delete(); break;
                case "5": report(); break;
                case "0": return;
                default: System.out.println("Invalid choice.");
            }
        }
    }

    public static void main(String[] args) {
        new EmployeeManager().run();
    }
}
