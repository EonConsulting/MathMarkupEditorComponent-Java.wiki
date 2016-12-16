Below is a typical FMath Java sample code which reads markup from a file and converts it to an image.


    import java.awt.image.BufferedImage; 
    import java.io.File; 
    import java.io.FileInputStream;
    import java.io.FileNotFoundException; 
    import java.io.IOException; 
    import java.util.Scanner;
    import javax.imageio.ImageIO;
    import fmath.ApplicationConfiguration;
    import fmath.components.MathMLFormula;

    public class GenerateImage {
    private static File fileMathML = new File("./pathToFile/filename.mathml");
    private static String folderGeneratedImage = "./images";
    private static String folderFonts = "./fonts";
    private static String folderGlyps = "./glyphs";
    public static void main(String[] args) throws IOException {
    ApplicationConfiguration.setFolderUrlForFonts(folderFonts);
    ApplicationConfiguration.setFolderUrlForGlyphs(folderGlyps);
    ApplicationConfiguration.setWebApp(false);

    String mathml = getFileAsString(fileMathML);
    MathMLFormula formula = new MathMLFormula();
    BufferedImage img = formula.drawImage(mathml);
    File file = new File(folderGeneratedImage + "/test.png");
    ImageIO.write(img, "png", file);
    System.out.println("--> Image generated in folder:" + folderGeneratedImage);
    }

    private static String getFileAsString(File fileSource) throws FileNotFoundException {
    Scanner scanner = null;
    StringBuffer sb = new StringBuffer();

    try {

        scanner = new Scanner(new FileInputStream(fileSource), "UTF-8");
        while (scanner.hasNextLine()) {
           sb.append(scanner.nextLine() + "\n");
        }
    } finally {
        if (scanner != null)
            scanner.close();
        }
        return sb.toString();
      }
    }