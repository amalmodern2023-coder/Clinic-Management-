<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>نظام مواعيد العيادة</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body { background-color: #f8f9fa; direction: rtl; }
    h1 { color: #0d6efd; }
    .container { max-width: 900px; }
    .card { margin-bottom: 15px; }
    .past { background-color: #f8d7da; }       /* أحمر فاتح للماضي */
    .today { background-color: #fff3cd; }      /* أصفر اليوم الحالي */
    .future { background-color: #d4edda; }     /* أخضر فاتح للمستقبل */
  </style>
</head>
<body>
  <div id="root"></div>

  <!-- React + ReactDOM + Babel -->
  <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

  <script type="text/babel">
    const { useState, useEffect, Suspense, lazy } = React;

    const AppointmentCard = lazy(() => Promise.resolve({
      default: ({ appt, onEdit, onDelete }) => {
        const todayStr = new Date().toISOString().split('T')[0];
        let cardClass = "future";
        if(appt.date < todayStr) cardClass = "past";
        else if(appt.date === todayStr) cardClass = "today";

        return (
          <div className={`card ${cardClass}`}>
            <div className="card-body d-flex justify-content-between align-items-center">
              <div>
                <h5 className="card-title mb-1">{appt.patientName}</h5>
                <p className="card-text mb-0">التاريخ: {appt.date}</p>
                <p className="card-text mb-0">الوقت: {appt.time}</p>
              </div>
              <div>
                <button className="btn btn-sm btn-warning me-2" onClick={() => onEdit(appt)}>تعديل</button>
                <button className="btn btn-sm btn-danger" onClick={() => onDelete(appt.id)}>حذف</button>
              </div>
            </div>
          </div>
        );
      }
    }));

    function App() {
      const [appointments, setAppointments] = useState([]);
      const [editingId, setEditingId] = useState(null);
      const [patientName, setPatientName] = useState("");
      const [date, setDate] = useState("");
      const [time, setTime] = useState("");
      const [search, setSearch] = useState("");
      const [alertMsg, setAlertMsg] = useState("");

      useEffect(() => {
        const stored = JSON.parse(localStorage.getItem("appointments")) || [];
        setAppointments(stored);
      }, []);

      useEffect(() => {
        localStorage.setItem("appointments", JSON.stringify(appointments));
      }, [appointments]);

      const showAlert = (msg) => {
        setAlertMsg(msg);
        setTimeout(() => setAlertMsg(""), 2000);
      };

      const handleSubmit = (e) => {
        e.preventDefault();
        if (!patientName || !date || !time) {
          alert("يرجى ملء جميع الحقول!");
          return;
        }
        if (editingId) {
          setAppointments(appointments.map(appt => 
            appt.id === editingId ? { id: editingId, patientName, date, time } : appt
          ));
          showAlert("تم تعديل الموعد بنجاح!");
          setEditingId(null);
        } else {
          const id = Date.now().toString();
          setAppointments([...appointments, { id, patientName, date, time }]);
          showAlert("تم إضافة الموعد بنجاح!");
        }
        setPatientName("");
        setDate("");
        setTime("");
      };

      const handleEdit = (appt) => {
        setEditingId(appt.id);
        setPatientName(appt.patientName);
        setDate(appt.date);
        setTime(appt.time);
      };

      const handleDelete = (id) => {
        if (!confirm("هل أنت متأكد من حذف هذا الموعد؟")) return;
        setAppointments(appointments.filter(appt => appt.id !== id));
        showAlert("تم حذف الموعد!");
      };

      const filteredAppointments = appointments.filter(appt =>
        appt.patientName.includes(search) || appt.date.includes(search)
      );

      return (
        <div className="container mt-5">
          <h1 className="text-center mb-4">نظام مواعيد العيادة</h1>
          {alertMsg && <div className="alert alert-success text-center">{alertMsg}</div>}

          <div className="mb-3">
            <input
              type="text"
              className="form-control"
              placeholder="ابحث باسم المريض أو التاريخ..."
              value={search}
              onChange={(e) => setSearch(e.target.value)}
            />
          </div>

          <form onSubmit={handleSubmit} className="mb-4">
            <div className="row g-2">
              <div className="col-md-4">
                <input type="text" className="form-control" placeholder="اسم المريض"
                  value={patientName} onChange={e => setPatientName(e.target.value)} />
              </div>
              <div className="col-md-3">
                <input type="date" className="form-control" value={date} onChange={e => setDate(e.target.value)} />
              </div>
              <div className="col-md-3">
                <input type="time" className="form-control" value={time} onChange={e => setTime(e.target.value)} />
              </div>
              <div className="col-md-2">
                <button className={`btn w-100 ${editingId ? "btn-success" : "btn-primary"}`}>
                  {editingId ? "تعديل" : "إضافة"}
                </button>
              </div>
            </div>
          </form>

          {filteredAppointments.length === 0 ? (
            <p className="text-center">لا توجد مواعيد.</p>
          ) : (
            <Suspense fallback={<p className="text-center">جارٍ تحميل المواعيد...</p>}>
              {filteredAppointments.map(appt => (
                <AppointmentCard key={appt.id} appt={appt} onEdit={handleEdit} onDelete={handleDelete} />
              ))}
            </Suspense>
          )}
        </div>
      );
    }

    const root = ReactDOM.createRoot(document.getElementById("root"));
    root.render(<App />);
  </script>
</body>
</html>
