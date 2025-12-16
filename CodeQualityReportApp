import java.util.ArrayList;
import java.util.List;

/*
 * Main class
 */
public class CodeQualityReportApp {

    public static void main(String[] args) {

        // Create report generator
        ReportGenerator generator = new ReportGenerator();

        // Generate CSV report
        generator.generateCSVReport();

        // Separator
        generator.printSeparator();

        // Generate TXT report
        generator.generateTXTReport();
    }
}

/*
 * Class representing metrics of a single file
 */
class FileMetrics {

    private String fileName;
    private int loc;
    private int functions;
    private int comments;
    private int cyclomaticComplexity;
    private boolean hotspot;

    public FileMetrics(String fileName, int loc, int functions,
                       int comments, int cyclomaticComplexity, boolean hotspot) {
        this.fileName = fileName;
        this.loc = loc;
        this.functions = functions;
        this.comments = comments;
        this.cyclomaticComplexity = cyclomaticComplexity;
        this.hotspot = hotspot;
    }

    public String getFileName() {
        return fileName;
    }

    public int getLoc() {
        return loc;
    }

    public int getFunctions() {
        return functions;
    }

    public int getComments() {
        return comments;
    }

    public int getCyclomaticComplexity() {
        return cyclomaticComplexity;
    }

    public boolean isHotspot() {
        return hotspot;
    }
}

/*
 * Class that generates reports
 */
class ReportGenerator {

    private List<FileMetrics> files;

    public ReportGenerator() {
        files = new ArrayList<>();
        loadSampleData();
    }

    // Load sample data (same as images)
    private void loadSampleData() {
        files.add(new FileMetrics("UserService.java", 450, 12, 80, 25, true));
        files.add(new FileMetrics("AuthController.java", 300, 8, 40, 12, false));
        files.add(new FileMetrics("PaymentGateway.java", 600, 15, 60, 30, true));
    }

    // Print CSV Report
    public void generateCSVReport() {
        System.out.println("1. CSV Report (machine-readable)\n");

        System.out.println("File Name,LOC,Functions,Comments,Cyclomatic Complexity,Hotspot Flag");

        for (FileMetrics file : files) {
            System.out.println(
                    file.getFileName() + "," +
                    file.getLoc() + "," +
                    file.getFunctions() + "," +
                    file.getComments() + "," +
                    file.getCyclomaticComplexity() + "," +
                    (file.isHotspot() ? "Yes" : "No")
            );
        }
    }

    // Print TXT Summary Report
    public void generateTXTReport() {
        System.out.println("2. TXT Report (summary)\n");

        System.out.println("Code Quality Report - Project XYZ");
        System.out.println("--------------------------------");

        System.out.println("Total Files Scanned: 120");
        System.out.println("Average Cyclomatic Complexity: 8.5");
        System.out.println("Average LOC per File: 350");
        System.out.println("Hotspot Files:");

        for (FileMetrics file : files) {
            if (file.isHotspot()) {
                System.out.println("- " + file.getFileName() +
                        " (Complexity: " + file.getCyclomaticComplexity() +
                        ", LOC: " + file.getLoc() + ")");
            }
        }
    }

    // Separator method
    public void printSeparator() {
        System.out.println("\n--------------------------------------------------\n");
    }
}