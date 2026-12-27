package com.example.trackme;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.sqlite.SQLiteDatabase;
import android.database.sqlite.SQLiteOpenHelper;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.content.Intent;

import androidx.appcompat.app.AppCompatActivity;

import com.google.mlkit.vision.codescanner.GmsBarcodeScanning;

import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.GregorianCalendar;
import java.util.Locale;

// ---------- THE PAGE ----------
public class MainActivity extends AppCompatActivity {

    private String equipmentId = "";   // the device we just scanned

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        DeviceDatabase database = new DeviceDatabase(this);

        // Find everything on the page
        Button scanButton = findViewById(R.id.scanButton);
        LinearLayout form = findViewById(R.id.form);
        TextView deviceText = findViewById(R.id.deviceText);
        TextView dateText = findViewById(R.id.dateText);
        EditText nameBox = findViewById(R.id.nameBox);
        Button saveButton = findViewById(R.id.saveButton);
        TextView messageText = findViewById(R.id.messageText);

        Button tableButton = findViewById(R.id.tableButton);
        tableButton.setOnClickListener(v ->
                startActivity(new Intent(this, TableActivity.class)));

        // STEP 1: scan the QR code
        scanButton.setOnClickListener(v -> {
            form.setVisibility(View.GONE);
            messageText.setText("");

            GmsBarcodeScanning.getClient(this).startScan()
                    .addOnSuccessListener(barcode -> {
                        String scannedText = String.valueOf(barcode.getRawValue()).trim();

                        if (database.deviceExists(scannedText)) {
                            equipmentId = scannedText;
                            deviceText.setText("Device: " + equipmentId);
                            dateText.setText("Date borrowed: " + dateAfterMonths(0));
                            nameBox.setText("");
                            form.setVisibility(View.VISIBLE);
                        } else {
                            messageText.setText("Device not found: " + scannedText);
                        }
                    })
                    .addOnFailureListener(error ->
                            messageText.setText("Scanner is not ready. Wait a minute and try again."));
        });

        // STEP 2: type the name and save
        saveButton.setOnClickListener(v -> {
            String name = nameBox.getText().toString().trim();

            if (name.isEmpty()) {
                messageText.setText("Please write your name");
            } else {
                String today = dateAfterMonths(0);
                String dueDate = dateAfterMonths(2);

                database.signOut(equipmentId, name, today, dueDate);

                form.setVisibility(View.GONE);
                messageText.setText("Successfully! " + equipmentId
                        + " is signed out. Due date is " + dueDate);
            }
        });
    }

    // 0 = today, 2 = two months from today
    private String dateAfterMonths(int months) {
        Calendar calendar = new GregorianCalendar();
        calendar.add(Calendar.MONTH, months);
        return new SimpleDateFormat("yyyy-MM-dd", Locale.US).format(calendar.getTime());
    }
}

// ---------- THE DATABASE (one table, saved inside the phone) ----------
class DeviceDatabase extends SQLiteOpenHelper {

    DeviceDatabase(Context context) {
        super(context, "trackme_loans.db", null, 1);
    }

    // Runs only once, the first time the app needs the database
    @Override
    public void onCreate(SQLiteDatabase db) {
        // The same columns as the Excel sheet
        db.execSQL("CREATE TABLE loans ("
                + "Firstname TEXT, "
                + "equipment_id TEXT, "
                + "date_borrowed TEXT, "
                + "length_of_loan_in_months INTEGER, "
                + "status TEXT, "
                + "due_date TEXT, "
                + "date_returned TEXT)");

        // The same rows as the Excel sheet
        db.execSQL("INSERT INTO loans VALUES ('Noura', 'tablet01', '2026-03-13', 2, 'returned', '2026-05-13', '2026-03-31')");
        db.execSQL("INSERT INTO loans VALUES ('Huda', 'tablet02', '2026-03-14', 2, 'returned', '2026-05-14', '2026-04-02')");
        db.execSQL("INSERT INTO loans VALUES ('Sara', 'tablet01', '2026-04-19', 2, 'out', '2026-06-19', NULL)");

    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        // Not needed for this simple app
    }

    // Is this device in our table?
    boolean deviceExists(String id) {
        Cursor cursor = getReadableDatabase().rawQuery(
                "SELECT equipment_id FROM loans WHERE equipment_id = ?", new String[]{id});
        boolean found = cursor.moveToFirst();
        cursor.close();
        return found;
    }

    // Add a new row for this loan (loan_id gets the next number by itself)
    void signOut(String id, String name, String borrowed, String due) {
        ContentValues values = new ContentValues();
        values.put("Firstname", name);
        values.put("equipment_id", id);
        values.put("date_borrowed", borrowed);
        values.put("length_of_loan_in_months", 2);
        values.put("status", "out");
        values.put("due_date", due);
        getWritableDatabase().insertOrThrow("loans", null, values);
    }
}
