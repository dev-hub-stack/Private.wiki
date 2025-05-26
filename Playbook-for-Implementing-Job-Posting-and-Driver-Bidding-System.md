
## **Playbook for Implementing Job Posting and Driver Bidding System**

This playbook will cover:

1. **Backend Implementation**
2. **Customer App Implementation**
3. **Driver App Implementation**
4. **Admin Panel Implementation**
5. **Testing & Deployment**

---

### **1. Backend Implementation**

#### **1.1. Database Changes**
1. Update the `fleetbase_orders` table:
   ```sql
   ALTER TABLE fleetbase_orders
   ADD COLUMN load_type VARCHAR(255),
   ADD COLUMN load_weight DECIMAL(10,2),
   ADD COLUMN pickup_address TEXT,
   ADD COLUMN destination_address TEXT,
   ADD COLUMN schedule_time TIMESTAMP,
   ADD COLUMN bidding_enabled BOOLEAN DEFAULT FALSE,
   ADD COLUMN bidding_start_time TIMESTAMP NULL,
   ADD COLUMN bidding_end_time TIMESTAMP NULL,
   ADD COLUMN winning_bid_uuid CHAR(36) NULL,
   ADD COLUMN base_price DECIMAL(10,2) NULL,
   ADD COLUMN max_price DECIMAL(10,2) NULL,
   ADD FOREIGN KEY (winning_bid_uuid) REFERENCES fleetbase_order_bids(uuid);
   ```

2. Create the `fleetbase_order_bids` table:
   ```sql
   CREATE TABLE fleetbase_order_bids (
       id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
       uuid CHAR(36) UNIQUE KEY,
       public_id VARCHAR(255) UNIQUE KEY,
       company_uuid CHAR(36),
       order_uuid CHAR(36),
       driver_uuid CHAR(36),
       amount DECIMAL(10,2) NOT NULL,
       currency VARCHAR(3) DEFAULT 'USD',
       note TEXT,
       status ENUM('pending', 'accepted', 'rejected', 'expired') DEFAULT 'pending',
       expires_at TIMESTAMP,
       created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
       deleted_at TIMESTAMP NULL,
       
       FOREIGN KEY (order_uuid) REFERENCES fleetbase_orders(uuid) ON DELETE CASCADE,
       FOREIGN KEY (driver_uuid) REFERENCES fleetbase_drivers(uuid) ON DELETE CASCADE,
       FOREIGN KEY (company_uuid) REFERENCES fleetbase_companies(uuid) ON DELETE CASCADE
   );
   ```

---

#### **1.2. API Endpoints**

1. **Create a Job**:
   - **Endpoint**: `POST /api/orders`
   - **Payload**:
     ```json
     {
       "load_type": "Fragile",
       "load_weight": 25.5,
       "pickup_address": "123 Main St",
       "destination_address": "456 Elm St",
       "schedule_time": "2025-06-01T10:00:00Z",
       "bidding_enabled": true,
       "base_price": 50.00,
       "max_price": 100.00
     }
     ```
   - **Response**: Job details with status `bidding` if bidding is enabled.

2. **Submit a Bid**:
   - **Endpoint**: `POST /api/driver/orders/{order_id}/bid`
   - **Payload**:
     ```json
     {
       "amount": 75.00,
       "note": "I can deliver this safely within 2 hours."
     }
     ```
   - **Response**: Confirmation of bid creation.

3. **Get Bids for a Job**:
   - **Endpoint**: `GET /api/orders/{order_id}/bids`
   - **Response**: List of bids with driver details.

4. **Accept a Bid**:
   - **Endpoint**: `PUT /api/orders/{order_id}/bids/{bid_id}/accept`
   - **Response**: Confirmation of driver assignment.

---

### **2. Customer App Implementation**

#### **2.1. Job Posting Form**
1. **UI Design**:
   - Use a multi-step form for job creation:
     - **Step 1**: Job details (load type, weight, addresses, schedule time).
     - **Step 2**: Enable bidding and specify base/max price (optional).

2. **Code Implementation**:
   - **React Native Form Example**:
     ```tsx
     const JobForm = () => {
         const [form, setForm] = useState({
             loadType: '',
             loadWeight: '',
             pickupAddress: '',
             destinationAddress: '',
             scheduleTime: '',
             biddingEnabled: false,
             basePrice: '',
             maxPrice: ''
         });

         const handleSubmit = async () => {
             const response = await fetch('/api/orders', {
                 method: 'POST',
                 headers: { 'Content-Type': 'application/json' },
                 body: JSON.stringify(form),
             });
             const result = await response.json();
             console.log('Job Created:', result);
         };

         return (
             <View>
                 <TextInput placeholder="Load Type" onChangeText={text => setForm({ ...form, loadType: text })} />
                 <TextInput placeholder="Load Weight" onChangeText={text => setForm({ ...form, loadWeight: text })} />
                 {/* Add other fields */}
                 <Button title="Submit" onPress={handleSubmit} />
             </View>
         );
     };
     ```

---

#### **2.2. Bid Review Screen**
1. **UI Design**:
   - Use cards to display bids:
     - Driver name, rating, bid amount, and optional note.

2. **Code Implementation**:
   - **React Native Fetch Example**:
     ```tsx
     const BidReview = ({ orderId }) => {
         const [bids, setBids] = useState([]);

         useEffect(() => {
             fetch(`/api/orders/${orderId}/bids`)
                 .then(response => response.json())
                 .then(data => setBids(data));
         }, []);

         return (
             <FlatList
                 data={bids}
                 renderItem={({ item }) => (
                     <View>
                         <Text>{item.driver.name}</Text>
                         <Text>{item.amount}</Text>
                         <Text>{item.note}</Text>
                     </View>
                 )}
             />
         );
     };
     ```

---

### **3. Driver App Implementation**

#### **3.1. Available Jobs for Bidding**
1. **UI Design**:
   - Show a list of jobs available for bidding with:
     - Pickup and destination addresses.
     - Base and max prices (if bidding).

2. **Code Implementation**:
   - **React Native Fetch Example**:
     ```tsx
     const AvailableJobs = () => {
         const [jobs, setJobs] = useState([]);

         useEffect(() => {
             fetch('/api/driver/bidding-orders')
                 .then(response => response.json())
                 .then(data => setJobs(data));
         }, []);

         return (
             <FlatList
                 data={jobs}
                 renderItem={({ item }) => (
                     <View>
                         <Text>{item.pickupAddress} → {item.destinationAddress}</Text>
                         <Text>Base Price: {item.basePrice}</Text>
                     </View>
                 )}
             />
         );
     };
     ```

---

#### **3.2. Submit a Bid**
1. **UI Design**:
   - A bidding modal with fields for bid amount and optional note.

2. **Code Implementation**:
   ```tsx
   const SubmitBid = ({ orderId }) => {
       const [amount, setAmount] = useState('');
       const [note, setNote] = useState('');

       const handleSubmit = async () => {
           const response = await fetch(`/api/driver/orders/${orderId}/bid`, {
               method: 'POST',
               headers: { 'Content-Type': 'application/json' },
               body: JSON.stringify({ amount, note }),
           });
           const result = await response.json();
           console.log('Bid Submitted:', result);
       };

       return (
           <View>
               <TextInput placeholder="Bid Amount" onChangeText={text => setAmount(text)} />
               <TextInput placeholder="Note" onChangeText={text => setNote(text)} />
               <Button title="Submit Bid" onPress={handleSubmit} />
           </View>
       );
   };
   ```

---

### **4. Admin Panel Implementation**

#### **4.1. Job Monitoring Dashboard**
1. **UI Design**:
   - A table displaying all jobs with statuses.
   - Action buttons for enabling bidding or manually assigning drivers.

2. **Code Implementation**:
   - **React Table Example**:
     ```tsx
     const JobsTable = () => {
         const [jobs, setJobs] = useState([]);

         useEffect(() => {
             fetch('/api/orders')
                 .then(response => response.json())
                 .then(data => setJobs(data));
         }, []);

         return (
             <Table>
                 {jobs.map(job => (
                     <Row>
                         <Cell>{job.pickupAddress}</Cell>
                         <Cell>{job.destinationAddress}</Cell>
                         <Cell>{job.status}</Cell>
                     </Row>
                 ))}
             </Table>
         );
     };
     ```

---

### **5. Testing & Deployment**

#### **5.1. Testing**
1. **Unit Tests**:
   - Test API endpoints and form submissions.
2. **Integration Tests**:
   - Simulate end-to-end workflows (Job Creation → Bidding → Assignment).

#### **5.2. Deployment**
- Deploy backend APIs, then release app updates to all users.

---

This playbook provides actionable steps for implementation. Let me know if you'd like further breakdowns!