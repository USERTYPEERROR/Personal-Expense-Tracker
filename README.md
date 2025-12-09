# Personal-Expense-Tracker
The Personal Expense Tracker is a simple and efficient desktop application designed to help users manage their daily financial activities with ease. The system allows users to record income and expenses, categorize transactions, view detailed summaries, and analyse spending patterns through visual reports.
ExpenseTracker.java
Code:
package Expense_Tracker;

import org.knowm.xchart.PieChart;
import org.knowm.xchart.PieChartBuilder;
import org.knowm.xchart.XChartPanel;

import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.sql.*;
import java.util.*;

public class ExpenseTracker extends JFrame {
    private Connection conn;
    private String username;
    private JTextField amountField, categoryField, dateField, monthlyBudgetField;
    private JTable table;
    private DefaultTableModel model;
    private JPanel mainPanel, inputPanel, buttonPanel, summaryPanel, chartPanel;
    private JLabel lblAmount, lblCategory, lblDate, lblBudget;
    private boolean darkMode = false;

    // ✅ new components
    private JProgressBar budgetProgress;
    private JTextField fromDateField, toDateField;
    private JLabel totalLabel, countLabel, topCategoryLabel;

    public ExpenseTracker(String username) {
        this.username = username;
        conn = DBConnection.getConnection();

        setTitle("Personal Expense Tracker - " + username);
        setSize(1300, 800);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        mainPanel = new JPanel(new BorderLayout(10, 10));
        mainPanel.setBackground(Color.WHITE);
        add(mainPanel);

        setupSummaryPanel();  // Fixed layout + scrollable
        setupInputPanel();
        setupButtons();
        setupTable();
        setupSortOptions();

        setVisible(true);
        loadExpenses();
        updateBudgetProgress();
        updateCategoryChart(null, null);
    }

    // ============================
    // ✅ Fixed Scrollable Summary Panel
    // ============================
    private void setupSummaryPanel() {
        summaryPanel = new JPanel();
        summaryPanel.setLayout(new BoxLayout(summaryPanel, BoxLayout.Y_AXIS));
        summaryPanel.setBorder(BorderFactory.createTitledBorder("Summary Overview"));
        summaryPanel.setBackground(Color.WHITE);

        // Progress bar
        budgetProgress = new JProgressBar(0, 100);
        budgetProgress.setStringPainted(true);
        budgetProgress.setMaximumSize(new Dimension(350, 30));
        budgetProgress.setAlignmentX(Component.CENTER_ALIGNMENT);
        summaryPanel.add(Box.createVerticalStrut(10));
        summaryPanel.add(budgetProgress);
        summaryPanel.add(Box.createVerticalStrut(10));

        // ✅ Chart panel enlarged
        chartPanel = new JPanel(new BorderLayout());
        chartPanel.setPreferredSize(new Dimension(400, 350)); // bigger chart
        chartPanel.setMaximumSize(new Dimension(450, 400));
        chartPanel.setAlignmentX(Component.CENTER_ALIGNMENT);
        summaryPanel.add(chartPanel);
        summaryPanel.add(Box.createVerticalStrut(20));

        // ✅ Summary info (Total spent etc.)
        JPanel statsPanel = new JPanel(new GridLayout(3, 1, 5, 5));
        statsPanel.setBackground(Color.WHITE);
        totalLabel = new JLabel("Total Spent: ₹0");
        countLabel = new JLabel("Total Entries: 0");
        topCategoryLabel = new JLabel("Top Category: -");
        statsPanel.add(totalLabel);
        statsPanel.add(countLabel);
        statsPanel.add(topCategoryLabel);
        statsPanel.setMaximumSize(new Dimension(400, 80));

        summaryPanel.add(statsPanel);
        summaryPanel.add(Box.createVerticalGlue());

        // ✅ Make scrollable
        JScrollPane scrollPane = new JScrollPane(summaryPanel);
        scrollPane.setPreferredSize(new Dimension(450, 700));
        scrollPane.setVerticalScrollBarPolicy(JScrollPane.VERTICAL_SCROLLBAR_AS_NEEDED);

        mainPanel.add(scrollPane, BorderLayout.EAST);
    }

    private void setupInputPanel() {
        inputPanel = new JPanel(new GridBagLayout());
        inputPanel.setBorder(BorderFactory.createTitledBorder("Enter Expense Details"));
        inputPanel.setBackground(Color.WHITE);

        GridBagConstraints gbc = new GridBagConstraints();
        gbc.insets = new Insets(5, 10, 5, 10);
        gbc.fill = GridBagConstraints.HORIZONTAL;

        lblAmount = new JLabel("Amount:");
        lblCategory = new JLabel("Category:");
        lblDate = new JLabel("Date (YYYY-MM-DD):");
        lblBudget = new JLabel("Monthly Budget:");

        amountField = new JTextField(15);
        categoryField = new JTextField(15);
        dateField = new JTextField(15);
        monthlyBudgetField = new JTextField(15);

        gbc.gridx = 0; gbc.gridy = 0;
        inputPanel.add(lblAmount, gbc);
        gbc.gridx = 1;
        inputPanel.add(amountField, gbc);

        gbc.gridx = 2;
        inputPanel.add(lblCategory, gbc);
        gbc.gridx = 3;
        inputPanel.add(categoryField, gbc);

        gbc.gridx = 0; gbc.gridy = 1;
        inputPanel.add(lblDate, gbc);
        gbc.gridx = 1;
        inputPanel.add(dateField, gbc);

        gbc.gridx = 2;
        inputPanel.add(lblBudget, gbc);
        gbc.gridx = 3;
        inputPanel.add(monthlyBudgetField, gbc);

        mainPanel.add(inputPanel, BorderLayout.NORTH);
    }

    private void setupButtons() {
        buttonPanel = new JPanel();
        buttonPanel.setBackground(Color.LIGHT_GRAY);

        JButton addBtn = new JButton("Add Expense");
        JButton editBtn = new JButton("Edit Selected");
        JButton deleteBtn = new JButton("Delete Selected");
        JButton themeBtn = new JButton("Toggle Theme");

        addBtn.setBackground(new Color(46, 204, 113));
        addBtn.setForeground(Color.WHITE);
        editBtn.setBackground(new Color(241, 196, 15));
        editBtn.setForeground(Color.WHITE);
        deleteBtn.setBackground(new Color(231, 76, 60));
        deleteBtn.setForeground(Color.WHITE);
        themeBtn.setBackground(new Color(52, 152, 219));
        themeBtn.setForeground(Color.WHITE);

        buttonPanel.add(addBtn);
        buttonPanel.add(editBtn);
        buttonPanel.add(deleteBtn);
        buttonPanel.add(themeBtn);

        JLabel fromLabel = new JLabel("From (YYYY-MM-DD):");
        fromDateField = new JTextField(10);
        JLabel toLabel = new JLabel("To (YYYY-MM-DD):");
        toDateField = new JTextField(10);
        JButton filterBtn = new JButton("Filter Expenses");
        JButton showAllBtn = new JButton("Show All");

        buttonPanel.add(fromLabel);
        buttonPanel.add(fromDateField);
        buttonPanel.add(toLabel);
        buttonPanel.add(toDateField);
        buttonPanel.add(filterBtn);
        buttonPanel.add(showAllBtn);

        addBtn.addActionListener(e -> {
            addExpense();
            updateBudgetProgress();
            updateCategoryChart(getFromDate(), getToDate());
        });
        editBtn.addActionListener(e -> {
            editExpense();
            updateBudgetProgress();
            updateCategoryChart(getFromDate(), getToDate());
        });
        deleteBtn.addActionListener(e -> {
            deleteExpense();
            updateBudgetProgress();
            updateCategoryChart(getFromDate(), getToDate());
        });
        themeBtn.addActionListener(e -> toggleTheme());

        filterBtn.addActionListener(e -> {
            String fromDate = getFromDate();
            String toDate = getToDate();
            if (fromDate.isEmpty() || toDate.isEmpty()) {
                JOptionPane.showMessageDialog(this, "Please enter both From and To dates!");
                return;
            }
            loadExpensesByDateRange(fromDate, toDate);
            updateBudgetProgress();
            updateCategoryChart(fromDate, toDate);
        });

        showAllBtn.addActionListener(e -> {
            loadExpenses();
            updateBudgetProgress();
            updateCategoryChart(null, null);
        });

        mainPanel.add(buttonPanel, BorderLayout.CENTER);
    }

    private String getFromDate() { return fromDateField.getText().trim(); }
    private String getToDate() { return toDateField.getText().trim(); }

    private void setupTable() {
        model = new DefaultTableModel(new String[]{"ID", "Amount", "Category", "Date"}, 0);
        table = new JTable(model);
        table.setFillsViewportHeight(true);
        JScrollPane scrollPane = new JScrollPane(table);
        mainPanel.add(scrollPane, BorderLayout.SOUTH);
    }

    private void setupSortOptions() {
        JPanel sortPanel = new JPanel();
        sortPanel.setBackground(Color.WHITE);
        JLabel sortLabel = new JLabel("Sort By:");
        String[] options = {"Amount (Low → High)", "Amount (High → Low)", "Date (Newest First)", "Category (A-Z)"};
        JComboBox<String> sortBox = new JComboBox<>(options);
        JButton sortBtn = new JButton("Sort");

        sortPanel.add(sortLabel);
        sortPanel.add(sortBox);
        sortPanel.add(sortBtn);

        mainPanel.add(sortPanel, BorderLayout.WEST);

        sortBtn.addActionListener(e -> {
            String choice = (String) sortBox.getSelectedItem();
            sortTable(choice);
        });
    }

    private void sortTable(String choice) {
        Vector<Vector> data = model.getDataVector();
        switch (choice) {
            case "Amount (Low → High)" -> data.sort(Comparator.comparing(v -> (Double) v.get(1)));
            case "Amount (High → Low)" -> data.sort((v1, v2) -> Double.compare((Double) v2.get(1), (Double) v1.get(1)));
            case "Date (Newest First)" -> data.sort((v1, v2) -> ((String) v2.get(3)).compareTo((String) v1.get(3)));
            case "Category (A-Z)" -> data.sort(Comparator.comparing(v -> (String) v.get(2)));
        }
        model.fireTableDataChanged();
    }

    // ✅ existing DB-related functions (unchanged)
    private void addExpense() {
        try (PreparedStatement ps = conn.prepareStatement(
                "INSERT INTO expenses (username, amount, category, date, monthly_budget) VALUES (?, ?, ?, ?, ?)")) {
            ps.setString(1, username);
            ps.setDouble(2, Double.parseDouble(amountField.getText()));
            ps.setString(3, categoryField.getText());
            ps.setString(4, dateField.getText());
            ps.setString(5, monthlyBudgetField.getText());
            ps.executeUpdate();
            loadExpenses();
            JOptionPane.showMessageDialog(this, "Expense added!");
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error adding: " + ex.getMessage());
        }
    }

    private void editExpense() {
        int row = table.getSelectedRow();
        if (row == -1) {
            JOptionPane.showMessageDialog(this, "Select expense first!");
            return;
        }
        int id = (int) model.getValueAt(row, 0);
        try (PreparedStatement ps = conn.prepareStatement(
                "UPDATE expenses SET amount=?, category=?, date=? WHERE id=? AND username=?")) {
            ps.setDouble(1, Double.parseDouble(amountField.getText()));
            ps.setString(2, categoryField.getText());
            ps.setString(3, dateField.getText());
            ps.setInt(4, id);
            ps.setString(5, username);
            ps.executeUpdate();
            loadExpenses();
            JOptionPane.showMessageDialog(this, "Updated!");
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error updating: " + ex.getMessage());
        }
    }

    private void deleteExpense() {
        int row = table.getSelectedRow();
        if (row == -1) {
            JOptionPane.showMessageDialog(this, "Select expense first!");
            return;
        }
        int id = (int) model.getValueAt(row, 0);
        try (PreparedStatement ps = conn.prepareStatement(
                "DELETE FROM expenses WHERE id=? AND username=?")) {
            ps.setInt(1, id);
            ps.setString(2, username);
            ps.executeUpdate();
            loadExpenses();
            JOptionPane.showMessageDialog(this, "Deleted!");
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error deleting: " + ex.getMessage());
        }
    }

    private void loadExpenses() {
        model.setRowCount(0);
        try (PreparedStatement ps = conn.prepareStatement(
                "SELECT id, amount, category, date FROM expenses WHERE username=?")) {
            ps.setString(1, username);
            ResultSet rs = ps.executeQuery();
            while (rs.next()) {
                model.addRow(new Object[]{
                        rs.getInt("id"),
                        rs.getDouble("amount"),
                        rs.getString("category"),
                        rs.getString("date")
                });
            }
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error loading: " + ex.getMessage());
        }
    }

    private void loadExpensesByDateRange(String from, String to) {
        model.setRowCount(0);
        try (PreparedStatement ps = conn.prepareStatement(
                "SELECT id, amount, category, date FROM expenses WHERE username=? AND date BETWEEN ? AND ?")) {
            ps.setString(1, username);
            ps.setString(2, from);
            ps.setString(3, to);
            ResultSet rs = ps.executeQuery();
            while (rs.next()) {
                model.addRow(new Object[]{
                        rs.getInt("id"),
                        rs.getDouble("amount"),
                        rs.getString("category"),
                        rs.getString("date")
                });
            }
        } catch (SQLException ex) {
            JOptionPane.showMessageDialog(this, "Error filtering: " + ex.getMessage());
        }
    }

    private void updateBudgetProgress() {
        double total = 0, budget = 0;
        int count = 0;
        String topCat = "-";
        double topAmt = 0;

        try (PreparedStatement ps = conn.prepareStatement(
                "SELECT SUM(amount), COUNT(*) FROM expenses WHERE username=?")) {
            ps.setString(1, username);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                total = rs.getDouble(1);
                count = rs.getInt(2);
            }
        } catch (SQLException e) { e.printStackTrace(); }

        try (PreparedStatement ps = conn.prepareStatement(
                "SELECT monthly_budget FROM expenses WHERE username=? AND monthly_budget IS NOT NULL LIMIT 1")) {
            ps.setString(1, username);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) budget = rs.getDouble(1);
        } catch (SQLException e) { e.printStackTrace(); }

        try (PreparedStatement ps = conn.prepareStatement(
                "SELECT category, SUM(amount) AS total FROM expenses WHERE username=? GROUP BY category ORDER BY total DESC LIMIT 1")) {
            ps.setString(1, username);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                topCat = rs.getString("category");
                topAmt = rs.getDouble("total");
            }
        } catch (SQLException e) { e.printStackTrace(); }

        if (budget > 0) {
            int percent = (int) ((total / budget) * 100);
            budgetProgress.setValue(Math.min(percent, 100));
            budgetProgress.setString("₹" + total + " / ₹" + budget + " (" + percent + "%)");
        } else {
            budgetProgress.setValue(0);
            budgetProgress.setString("No Budget Set");
        }

        totalLabel.setText("Total Spent: ₹" + total);
        countLabel.setText("Total Entries: " + count);
        topCategoryLabel.setText("Top Category: " + topCat + " (₹" + topAmt + ")");
    }

    private void updateCategoryChart(String from, String to) {
        Map<String, Double> categoryData = new LinkedHashMap<>();
        String query = (from != null && to != null && !from.isEmpty() && !to.isEmpty())
                ? "SELECT category, SUM(amount) FROM expenses WHERE username=? AND date BETWEEN ? AND ? GROUP BY category"
                : "SELECT category, SUM(amount) FROM expenses WHERE username=? GROUP BY category";

        try (PreparedStatement ps = conn.prepareStatement(query)) {
            ps.setString(1, username);
            if (from != null && to != null && !from.isEmpty() && !to.isEmpty()) {
                ps.setString(2, from);
                ps.setString(3, to);
            }
            ResultSet rs = ps.executeQuery();
            while (rs.next()) {
                categoryData.put(rs.getString(1), rs.getDouble(2));
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }

        PieChart chart = new PieChartBuilder().width(400).height(350).title("Category Summary").build();
        if (categoryData.isEmpty()) chart.addSeries("No Data", 1);
        else for (String cat : categoryData.keySet()) chart.addSeries(cat, categoryData.get(cat));

        chartPanel.removeAll();
        chartPanel.add(new XChartPanel<>(chart), BorderLayout.CENTER);
        chartPanel.revalidate();
        chartPanel.repaint();
    }

    private void toggleTheme() {
        darkMode = !darkMode;
        Color bg = darkMode ? new Color(45, 45, 45) : Color.WHITE;
        Color fg = darkMode ? Color.WHITE : Color.BLACK;
        inputPanel.setBackground(bg);
        buttonPanel.setBackground(darkMode ? new Color(60, 60, 60) : Color.LIGHT_GRAY);
        summaryPanel.setBackground(bg);
        chartPanel.setBackground(bg);
        lblAmount.setForeground(fg);
        lblCategory.setForeground(fg);
        lblDate.setForeground(fg);
        lblBudget.setForeground(fg);
        table.setBackground(darkMode ? new Color(60, 60, 60) : Color.WHITE);
        table.setForeground(fg);
    }
}
