
import java.util.ArrayList;
import java.util.List;

class Student {
    String studentId;
    String name;
    double score;
    public Student(String studentId, String name, double score) {
        this.studentId = studentId;
        this.name = name;
        this.score = score;
    }
    @Override
    public String toString() {
        return studentId + " - " + name + " - " + score;
    }
}
class StudentList {
    List<Student> students = new ArrayList<>();
    public void addStudent(Student s) {
        students.add(s);
    }
    public void displayStudents() {
        for (Student s : students) {
            System.out.println(s);
        }
    }
    public Student searchStudent(String id) {
        for (Student s : students) {
            if (s.studentId.equals(id)) {
                return s;
            }
        }
        return null;
    }
    // QuickSort
    public List<Student> quickSort(List<Student> arr) {
        if (arr.size() <= 1) {
            return arr;
        }
        double pivot = arr.get(arr.size() / 2).score;
        List<Student> left = new ArrayList<>();
        List<Student> middle = new ArrayList<>();
        List<Student> right = new ArrayList<>();
        for (Student s : arr) {
            if (s.score > pivot) {
                left.add(s);
            } else if (s.score == pivot) {
                middle.add(s);
            } else {
                right.add(s);
            }
        }
        List<Student> result = new ArrayList<>();
        result.addAll(quickSort(left));
        result.addAll(middle);
        result.addAll(quickSort(right));
        return result;
    }
    public void sortStudents() {
        students = quickSort(students);
    }
}
public class Main {
    public static void main(String[] args) {
        StudentList sl = new StudentList();
        sl.addStudent(new Student("S01", "An", 8.5));
        sl.addStudent(new Student("S02", "Binh", 7.2));
        sl.addStudent(new Student("S03", "Chi", 9.1));
        sl.addStudent(new Student("S04", "Dung", 6.8));
        System.out.println("Danh sách ban đầu:");
        sl.displayStudents();
        sl.sortStudents();
        System.out.println("\nBảng xếp hạng:");
        sl.displayStudents();
        System.out.println("\nTìm sinh viên S02:");
        Student result = sl.searchStudent("S02");
        if (result != null) {
            System.out.println(result);
        } else {
            System.out.println("Không tìm thấy");
        }
    }
}
