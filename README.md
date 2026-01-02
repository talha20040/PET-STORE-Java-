[Pet.java](https://github.com/user-attachments/files/24411819/Pet.java)# PET-STORE-Java-
[Uploading Petimport javax.swing.ImageIcon;

abstract class Pet {
    int id;
    String name;
    int age;
    String breed;
    boolean adopted = false;
    ImageIcon image;

    Pet(int id, String name, int age, String breed, ImageIcon image) {
        this.id = id;
        this.name = name;
        this.age = age;
        this.breed = breed;
        this.image = image;
    }

    abstract String details();
}
.java…]()

[Cat.java](https://github.com/user-attachments/files/24411815/Cat.java)[Dog.java](https://github.com/user-attachments/files/24411816/Dog.java)[Turtle.java](https://github.com/user-attachments/files/24411818/Turtle.java)
[Rabbit.java](https://github.com/user-attachments/files/24411817/Rabbit.java)


[PetAdoptionCenterGUI.java](https://github.com/user-attachments/files/24411812/PetAdoptionCenterGUI.java)
import javax.swing.*;
import javax.swing.border.EmptyBorder;
import javax.swing.border.TitledBorder;
import java.awt.*;
import java.util.ArrayList;

// --- MAIN GUI CLASS ---
public class PetAdoptionCenterGUI extends JFrame {
    ArrayList<Pet> pets = new ArrayList<>();

    // Custom Color Palette for the Pet Store
    Color bgPrimary = new Color(255, 252, 240); // Soft Cream
    Color bgSecondary = new Color(245, 235, 210); // Tan/Sand
    Color accentColor = new Color(100, 150, 100); // Leaf Green
    Color textColor = new Color(50, 30, 20);      // Deep Coffee Brown

    JTextField idField = new JTextField();
    JTextField nameField = new JTextField();
    JTextField ageField = new JTextField();
    JTextField breedField = new JTextField();
    JTextField extraField = new JTextField();
    JTextField imagePathField = new JTextField();

    JTextArea display = new JTextArea();
    JLabel petImageLabel = new JLabel();

    public PetAdoptionCenterGUI() {
        setTitle("🐾 The Friendly Pet Store");
        setSize(900, 650);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout(15, 15));
        getContentPane().setBackground(bgPrimary);

        // --- Input Panel ---
        JPanel input = new JPanel(new GridLayout(7, 2, 8, 8));
        input.setBackground(bgPrimary);
        input.setBorder(new EmptyBorder(15, 15, 15, 15));

        addStyledLabel(input, " Pet ID:"); input.add(idField);
        addStyledLabel(input, " Name:"); input.add(nameField);
        addStyledLabel(input, " Age:"); input.add(ageField);
        addStyledLabel(input, " Breed:"); input.add(breedField);
        addStyledLabel(input, " Extra Info:"); input.add(extraField);
        addStyledLabel(input, " Image Path:"); input.add(imagePathField);

        JButton chooseImage = createStyledButton("Choose Photo", new Color(180, 210, 230));
        input.add(chooseImage);

        // --- Animal Type Buttons ---
        JPanel animalButtons = new JPanel(new GridLayout(1, 4, 5, 5));
        animalButtons.setBackground(bgPrimary);
        JButton addDog = createStyledButton("Add Dog", accentColor);
        JButton addCat = createStyledButton("Add Cat", accentColor);
        JButton addRabbit = createStyledButton("Add Rabbit", accentColor);
        JButton addTurtle = createStyledButton("Add Turtle", accentColor);
        animalButtons.add(addDog); animalButtons.add(addCat);
        animalButtons.add(addRabbit); animalButtons.add(addTurtle);
        input.add(animalButtons);

        // --- Center Display Area ---
        display.setEditable(false);
        display.setFont(new Font("Monospaced", Font.BOLD, 13));
        display.setBackground(Color.WHITE);
        JScrollPane scroll = new JScrollPane(display);
        scroll.setBorder(BorderFactory.createTitledBorder(
            BorderFactory.createLineBorder(accentColor), "Available Pets", 
            TitledBorder.LEFT, TitledBorder.TOP, null, textColor));

        // --- Right Side Image Panel ---
        petImageLabel.setPreferredSize(new Dimension(280, 280));
        petImageLabel.setOpaque(true);
        petImageLabel.setBackground(Color.WHITE);
        petImageLabel.setBorder(BorderFactory.createLineBorder(accentColor, 2));
        petImageLabel.setHorizontalAlignment(JLabel.CENTER);

        // --- Bottom Actions Panel ---
        JPanel actions = new JPanel();
        actions.setBackground(bgSecondary);
        JButton view = createStyledButton("Refresh List", new Color(255, 180, 50));
        JButton adopt = createStyledButton("Adopt Now", new Color(255, 100, 100));
        actions.add(view); actions.add(adopt);

        // Assemble the UI
        JPanel topSection = new JPanel(new BorderLayout());
        topSection.add(input, BorderLayout.CENTER);
        topSection.add(actions, BorderLayout.SOUTH);

        add(topSection, BorderLayout.NORTH);
        add(scroll, BorderLayout.CENTER);
        add(petImageLabel, BorderLayout.EAST);

        // --- Button Logic ---
        chooseImage.addActionListener(e -> {
            JFileChooser fc = new JFileChooser();
            if (fc.showOpenDialog(this) == JFileChooser.APPROVE_OPTION) {
                imagePathField.setText(fc.getSelectedFile().getAbsolutePath());
            }
        });

        addDog.addActionListener(e -> addPet("Dog"));
        addCat.addActionListener(e -> addPet("Cat"));
        addRabbit.addActionListener(e -> addPet("Rabbit"));
        addTurtle.addActionListener(e -> addPet("Turtle"));
        view.addActionListener(e -> viewPets());
        adopt.addActionListener(e -> adoptPet());

        setLocationRelativeTo(null);
        setVisible(true);
    }

    private void addStyledLabel(JPanel p, String txt) {
        JLabel l = new JLabel(txt);
        l.setFont(new Font("SansSerif", Font.BOLD, 13));
        l.setForeground(textColor);
        p.add(l);
    }

    private JButton createStyledButton(String txt, Color c) {
        JButton b = new JButton(txt);
        b.setBackground(c);
        b.setOpaque(true);
        b.setBorderPainted(true);
        b.setFocusPainted(false);
        b.setFont(new Font("SansSerif", Font.BOLD, 12));
        return b;
    }

    // --- LOGIC METHODS (Only one of each!) ---

    void addPet(String type) {
        try {
            int id = Integer.parseInt(idField.getText().trim());
            String name = nameField.getText();
            int age = Integer.parseInt(ageField.getText().trim());
            String breed = breedField.getText();
            String extra = extraField.getText();
            ImageIcon image = (!imagePathField.getText().isEmpty()) ? new ImageIcon(imagePathField.getText()) : null;

            switch(type) {
                case "Dog": pets.add(new Dog(id, name, age, breed, extra, image)); break;
                case "Cat": pets.add(new Cat(id, name, age, breed, extra, image)); break;
                case "Rabbit": pets.add(new Rabbit(id, name, age, breed, extra, image)); break;
                case "Turtle": pets.add(new Turtle(id, name, age, breed, extra, image)); break;
            }
            display.append("✅ Added " + type + ": " + name + "\n");
            clear();
        } catch(Exception ex) {
            JOptionPane.showMessageDialog(this, "Error: Check ID and Age!");
        }
    }

    void viewPets() {
        display.setText("--- PET STORE INVENTORY ---\n");
        for(Pet p : pets) {
            if(!p.adopted) {
                display.append(p.details() + "\n------------------\n");
                if(p.image != null) {
                    Image img = p.image.getImage().getScaledInstance(250, 250, Image.SCALE_SMOOTH);
                    petImageLabel.setIcon(new ImageIcon(img));
                }
            }
        }
    }

    void adoptPet() {
        try {
            int pid = Integer.parseInt(idField.getText().trim());
            for(Pet p : pets) {
                if(p.id == pid && !p.adopted) {
                    p.adopted = true;
                    display.setText("🎉 Congratulations! " + p.name + " was adopted!");
                    petImageLabel.setIcon(null);
                    return;
                }
            }
            display.append("ID not found or already adopted.\n");
        } catch(Exception e) {
            JOptionPane.showMessageDialog(this, "Enter the Pet ID to adopt!");
        }
    }

    void clear() {
        idField.setText(""); nameField.setText(""); ageField.setText("");
        breedField.setText(""); extraField.setText(""); imagePathField.setText("");
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new PetAdoptionCenterGUI());
    }
}

// --- SUPPORTING DATA CLASSES ---

abstract class Pet {
    int id, age;
    String name, breed, extra;
    boolean adopted = false;
    ImageIcon image;
    Pet(int id, String name, int age, String breed, String extra, ImageIcon image) {
        this.id = id; this.name = name; this.age = age;
        this.breed = breed; this.extra = extra; this.image = image;
    }
    abstract String details();
}

class Dog extends Pet {
    Dog(int i, String n, int a, String b, String e, ImageIcon img) { super(i,n,a,b,e,img); }
    String details() { return "[DOG] ID:" + id + " | Name:" + name + " | Breed:" + breed + " | Bark:" + extra; }
}

class Cat extends Pet {
    Cat(int i, String n, int a, String b, String e, ImageIcon img) { super(i,n,a,b,e,img); }
    String details() { return "[CAT] ID:" + id + " | Name:" + name + " | Breed:" + breed + " | Mood:" + extra; }
}

class Rabbit extends Pet {
    Rabbit(int i, String n, int a, String b, String e, ImageIcon img) { super(i,n,a,b,e,img); }
    String details() { return "[RABBIT] ID:" + id + " | Name:" + name + " | Ears:" + extra; }
}

class Turtle extends Pet {
    Turtle(int i, String n, int a, String b, String e, ImageIcon img) { super(i,n,a,b,e,img); }
    String details() { return "[TURTLE] ID:" + id + " | Name:" + name + " | Speed:" + extra; }
}
