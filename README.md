# Java-Project
My Second Year Java Project
import java.util.ArrayList;
import java.util.Scanner;

// Train Class
class Train {
    int trainNo;
    String name;
    String source;
    String destination;
    int seats;
    double fare;

    Train(int trainNo, String name, String source, String destination, int seats, double fare) {
        this.trainNo = trainNo;
        this.name = name;
        this.source = source;
        this.destination = destination;
        this.seats = seats;
        this.fare = fare;
    }
}

// ticket class
class Ticket {
    static int idCounter = 1;
    int ticketId;
    String passengerName;
    Train train;

    Ticket(String passengerName, Train train) {
        this.ticketId = idCounter++;
        this.passengerName = passengerName;
        this.train = train;
    }
}

// Main System Class
public class RailwaySystem {

    static ArrayList<Train> trains = new ArrayList<>();
    static ArrayList<Ticket> tickets = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    // Initialize Train Data
    public static void addDefaultTrains() {
        trains.add(new Train(101, "Rajdhani Express", "Mumbai", "Delhi", 50, 1200));
        trains.add(new Train(202, "Shatabdi Express", "Pune", "Nagpur", 60, 850));
        trains.add(new Train(303, "Duronto Express", "Delhi", "Kolkata", 40, 1500));
        trains.add(new Train(404, "Garib Rath", "Mumbai", "Jaipur", 80, 600));
    }

    // 1. View All Trains
    public static void showTrains() {
        System.out.println("\n--- Available Trains ---");
        for (Train t : trains) {
            System.out.println(t.trainNo + " - " + t.name + " (" + t.source + " → " +
                               t.destination + "), Seats: " + t.seats + ", Fare: Rs." + t.fare);
        }
        System.out.println();
    }

    // 2. Book Ticket
    public static void bookTicket() {
        System.out.print("Enter Train Number: ");
        int tno = sc.nextInt();
        Train selected = null;

        for (Train t : trains) {
            if (t.trainNo == tno) {
                selected = t;
                break;
            }
        }

        if (selected == null) {
            System.out.println("Invalid Train Number!\n");
            return;
        }

        if (selected.seats <= 0) {
            System.out.println("No seats available!\n");
            return;
        }

        System.out.print("Enter Passenger Name: ");
        String name = sc.next();

        Ticket ticket = new Ticket(name, selected);
        tickets.add(ticket);
        selected.seats--;

        System.out.println("Ticket Booked Successfully! Ticket ID: " + ticket.ticketId + "\n");
    }

   // 3.cancel ticket
    public static void cancelTicket() {
        System.out.print("Enter Ticket ID to Cancel: ");
        int id = sc.nextInt();

        Ticket toRemove = null;

        for (Ticket t : tickets) {
            if (t.ticketId == id) {
                toRemove = t;
                break;
            }
        }

        if (toRemove != null) {
            tickets.remove(toRemove);
            toRemove.train.seats++;
            System.out.println("Ticket Cancelled Successfully!\n");
        } else {
            System.out.println("Ticket Not Found!\n");
        }
    }

    // 4. View Booked Tickets
    public static void viewTickets() {
        if (tickets.isEmpty()) {
            System.out.println("No Tickets Booked Yet.\n");
            return;
        }

        System.out.println("\n--- Booked Tickets ---");
        for (Ticket t : tickets) {
            System.out.println("Ticket ID: " + t.ticketId +
                               ", Name: " + t.passengerName +
                               ", Train: " + t.train.name +
                               " (" + t.train.source + " → " + t.train.destination + ")");
        }
        System.out.println();
    }

    // Main Program
    public static void main(String[] args) {
        addDefaultTrains();

        while (true) {
            System.out.println("=== Railway Ticket Booking System ===");
            System.out.println("1. View Trains");
            System.out.println("2. Book Ticket");
            System.out.println("3. Cancel Ticket");
            System.out.println("4. View Booked Tickets");
            System.out.println("5. Exit");
            System.out.print("Enter Choice: ");

            int ch = sc.nextInt();

            switch (ch) {
                case 1: showTrains(); break;
                case 2: bookTicket(); break;
                case 3: cancelTicket(); break;
                case 4: viewTickets(); break;
                case 5:
                    System.out.println("Thank you for using Railway System!");
                    return;
                default:
                    System.out.println("Invalid Choice!\n");
            }
        }
    }
}

