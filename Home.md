import mysql.connector
class passenger:
    def __init__(self,passenger_name,pnr,age,gender,email_id,phone_no):
        self.passenger_name=passenger_name
        self.pnr =pnr
        self.age =age
        self.gender=gender
        self.email_id=email_id
        self.phone_no=phone_no


    def Addpassenger(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

        #db = MySQLdb.connect("localhost", "root", "", "mvc")
        cursor = db.cursor()
        sql = "INSERT INTO passenger(passenger_name,pnr,age,gender,email_id,phone_no) VALUES('" + self.passenger_name +"','"+ self.pnr + "','" + (self.age) + "','"+ self.gender+ "','"+ self.email_id+ "','"+ self.phone_no + "')"
        try:
            cursor.execute(sql)
            db.commit()
            return 1
        except:
            raise
            db.rollback()
            return 0

        db.close()

    def Showpassenger(self):
        db = mysql.connector.connect(user='root',password='root',host='127.0.0.1',port='3306',database='online_train_ticket_booking')

            # prepare a cursor object using cursor() method
        cursor = db.cursor()

            # Prepare SQL query to INSERT a record into the database.
        sql = "SELECT * FROM passenger"

        try:
                # Execute the SQL command
            cursor.execute(sql)
                # Fetch all the rows in a list of lists.
            results = cursor.fetchall()
                #            print results
            for row in results:
                passenger_name = row[0]
                pnr= row[1]
                age = row[2]
                gender=row[3]
                email_id=row[4]
                phone_no=row[5]


                print("\npassenger_name=%s,pnr=%s,age=%s,gender=%s,email_id=%s,phone_no=%s\n" % (passenger_name, pnr,age,gender,email_id,phone_no))
        except:
            print("Error: unable to fecth data")

            # disconnect from server
            db.close()

    def Updatepassenger(self):
        db = mysql.connector.connect(user='root', password='root', host='127.0.0.1', port='3306',database='online_train_ticket_booking')
        cursor = db.cursor()
        sql = "Updatepassenger setpassenger_name='" +(self.passenger_name)+ "',pnr='"+(self.pnr)+"' ,age='" +str(self.age) +"',gender='" +(self.gender)+"',email_id='" +(self.email_id) +"',phone_no='" +(self.phone_no) +"'where pnr='" +(self.pnr)+"'"
        try:
            cursor.execute(sql)
            db.commit()
        except:
            raise
            db.rollback()

    def Deletepassenger(self):
        db = mysql.connector.connect(user='root', password='root', host='127.0.0.1', port='3306',
                                             database='online_train_ticket_booking')
        cursor = db.cursor()
        sql = "Delete from passenger where pnr=" + (self.pnr)
        try:
            cursor.execute(sql)
            db.commit()
        except:
            raise
            db.rollback()

            db.close()

        db.close()

