import java.io.*;
import java.util.*;

// 1. BOOK ENTITY
class Book implements Serializable {
    private static final long serialVersionUID = 1L;
    String id, title, author;
    boolean isAvailable = true;

    public Book(String id, String title, String author) {
        this.id = id; this.title = title; this.author = author;
    }
    public String toString() {
        return "ID: " + id + " | Book: " + title + " | Author: " + author + " | Status: " + (isAvailable ? "Available" : "Borrowed");
    }
}

// 2. STUDENT ENTITY
class Student implements Serializable {
    private static final long serialVersionUID = 1L;
    String studentId, name;
    List<String> borrowedBooks = new ArrayList<>();

    public Student(String studentId, String name) {
        this.studentId = studentId; this.name = name;
    }
    public String toString() {
        return "ID: " + studentId + " | Name: " + name + " | Borrowed Count: " + borrowedBooks.size();
    }
}

// 3. MAIN RUNNING SYSTEM
public class LibrarySystem {
    private static Map<String, Book> books = new HashMap<>();
    private static Map<String, Student> students = new HashMap<>();
    private static final String FILE_NAME = "library_db.dat";

    @SuppressWarnings("unchecked")
    public static void main(String[] args) {
        // Auto Load saved files if exists
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(FILE_NAME))) {
            Object[] data = (Object[]) ois.readObject();
            books = (Map<String, Book>) data[0];
            students = (Map<String, Student>) data[1];
        } catch (Exception e) {
            System.out.println("Fresh Database Created!");
        }

        Scanner sc = new Scanner(System.in);
        while (true) {
            System.out.println("\n=== COGNEVANCE LIBRARY SYSTEM ===");
            System.out.println("1. Add Book       2. View Books       3. Delete Book");
            System.out.println("4. Add Student    5. View Students    6. Issue Book");
            System.out.println("7. Return Book    8. Exit");
            System.out.print("Enter Choice (1-8): ");

            try {
                int ch = Integer.parseInt(sc.nextLine().trim());
                switch (ch) {
                    case 1:
                        System.out.print("Book ID: "); String bid = sc.nextLine().trim();
                        System.out.print("Title: "); String t = sc.nextLine().trim();
                        System.out.print("Author: "); String a = sc.nextLine().trim();
                        if(!bid.isEmpty()) { books.put(bid, new Book(bid, t, a)); save(); System.out.println("Saved!"); }
                        break;
                    case 2:
                        if(books.isEmpty()) System.out.println("No Books Found.");
                        else books.values().forEach(System.out::println); 
                        break;
                    case 3:
                        System.out.print("Enter Book ID to Delete: "); 
                        books.remove(sc.nextLine().trim()); save(); System.out.println("Deleted!"); 
                        break;
                    case 4:
                        System.out.print("Student ID: "); String sid = sc.nextLine().trim();
                        System.out.print("Student Name: "); String n = sc.nextLine().trim();
                        if(!sid.isEmpty()) { students.put(sid, new Student(sid, n)); save(); System.out.println("Registered!"); }
                        break;
                    case 5:
                        if(students.isEmpty()) System.out.println("No Students Found.");
                        else students.values().forEach(System.out::println); 
                        break;
                    case 6:
                        System.out.print("Book ID: "); String b = sc.nextLine().trim();
                        System.out.print("Student ID: "); String s = sc.nextLine().trim();
                        if(books.containsKey(b) && students.containsKey(s) && books.get(b).isAvailable) {
                            books.get(b).isAvailable = false; students.get(s).borrowedBooks.add(b); save();
                            System.out.println("Book Issued Successfully!");
                        } else { System.out.println("Error: Check ID or Book Status."); }
                        break;
                    case 7:
                        System.out.print("Book ID: "); String rb = sc.nextLine().trim();
                        System.out.print("Student ID: "); String rs = sc.nextLine().trim();
                        if(books.containsKey(rb) && students.containsKey(rs) && students.get(rs).borrowedBooks.contains(rb)) {
                            books.get(rb).isAvailable = true; students.get(rs).borrowedBooks.remove(rb); save();
                            System.out.println("Book Returned Successfully!");
                        } else { System.out.println("Invalid Return Details."); }
                        break;
                    case 8:
                        System.out.println("Exiting Application..."); sc.close(); System.exit(0);
                    default:
                        System.out.println("Invalid Input.");
                }
            } catch (Exception e) {
                System.out.println("Input Error! Try again.");
            }
        }
    }

    // Storage Save Function
    private static void save() {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(FILE_NAME))) {
            oos.writeObject(new Object[]{books, students});
        } catch (IOException e) {
            System.out.println("File Save Error.");
        }
    }
}
