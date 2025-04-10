#Let's create a Flask-based web interface that you can access from any browser:

'#!/usr/bin/env python3
import os
import sqlite3
from flask import Flask, render_template, request, redirect, url_for, flash, jsonify

app = Flask(__name__)
app.secret_key = "alarmsystem_secret_key"
DB_FILE = "alarmsys.db"

def initialize_database():
    """Create the database if it doesn't exist yet"""
    if not os.path.exists(DB_FILE):
        conn = sqlite3.connect(DB_FILE)
        cursor = conn.cursor()
        
        # Create the table with required fields
        cursor.execute('''
        CREATE TABLE alarms (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            LocationID TEXT NOT NULL,
            County TEXT NOT NULL,
            AlarmType TEXT NOT NULL,
            URN TEXT NOT NULL,
            Description TEXT
        )
        ''')
        
        conn.commit()
        conn.close()
        print(f"Database {DB_FILE} created successfully")
    else:
        print(f"Database {DB_FILE} already exists")

# Initialize database when the app starts
initialize_database()

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/add', methods=['GET', 'POST'])
def add_record():
    if request.method == 'POST':
        location_id = request.form['location_id'].strip()
        county = request.form['county'].strip()
        alarm_type = request.form['alarm_type'].strip()
        urn = request.form['urn'].strip()
        description = request.form.get('description', '').strip()
        
        # Validate required fields
        if not location_id or not county or not alarm_type or not urn:
            flash('LocationID, County, AlarmType, and URN are required fields!', 'error')
            return redirect(url_for('add_record'))
        
        # Save to database
        try:
            conn = sqlite3.connect(DB_FILE)
            cursor = conn.cursor()
            
            cursor.execute('''
            INSERT INTO alarms (LocationID, County, AlarmType, URN, Description)
            VALUES (?, ?, ?, ?, ?)
            ''', (location_id, county, alarm_type, urn, description))
            
            conn.commit()
            conn.close()
            
            flash('Record added successfully!', 'success')
            return redirect(url_for('view_records'))
            
        except sqlite3.Error as e:
            flash(f'Database Error: {e}', 'error')
            return redirect(url_for('add_record'))
    
    return render_template('add_record.html')

@app.route('/view')
def view_records():
    filter_column = request.args.get('filter_column', '')
    filter_text = request.args.get('filter_text', '')
    
    conn = sqlite3.connect(DB_FILE)
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()
    
    if filter_column and filter_text:
        query = f"SELECT * FROM alarms WHERE {filter_column} LIKE ?"
        cursor.execute(query, (f"%{filter_text}%",))
    else:
        cursor.execute("SELECT * FROM alarms")
    
    records = cursor.fetchall()
    conn.close()
    
    return render_template('view_records.html', records=records, 
                          filter_column=filter_column, filter_text=filter_text)

@app.route('/edit/<int:id>', methods=['GET', 'POST'])
def edit_record(id):
    conn = sqlite3.connect(DB_FILE)
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()
    
    if request.method == 'POST':
        location_id = request.form['location_id'].strip()
        county = request.form['county'].strip()
        alarm_type = request.form['alarm_type'].strip()
        urn = request.form['urn'].strip()
        description = request.form.get('description', '').strip()
        
        # Validate required fields
        if not location_id or not county or not alarm_type or not urn:
            flash('LocationID, County, AlarmType, and URN are required fields!', 'error')
            return redirect(url_for('edit_record', id=id))
        
        try:
            cursor.execute('''
            UPDATE alarms
            SET LocationID = ?, County = ?, AlarmType = ?, URN = ?, Description = ?
            WHERE id = ?
            ''', (location_id, county, alarm_type, urn, description, id))
            
            conn.commit()
            flash('Record updated successfully!', 'success')
            return redirect(url_for('view_records'))
            
        except sqlite3.Error as e:
            flash(f'Database Error: {e}', 'error')
    
    # Get the record for editing
    cursor.execute("SELECT * FROM alarms WHERE id = ?", (id,))
    record = cursor.fetchone()
    conn.close()
    
    if not record:
        flash('Record not found!', 'error')
        return redirect(url_for('view_records'))
    
    return render_template('edit_record.html', record=record)

@app.route('/delete/<int:id>', methods=['POST'])
def delete_record(id):
    try:
        conn = sqlite3.connect(DB_FILE)
        cursor = conn.cursor()
        cursor.execute("DELETE FROM alarms WHERE id = ?", (id,))
        conn.commit()
        conn.close()
        flash('Record deleted successfully!', 'success')
    except sqlite3.Error as e:
        flash(f'Database Error: {e}', 'error')
    
    return redirect(url_for('view_records'))

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
'