<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نظام إدارة العيادة الذكي</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

<style>
body{
    background:linear-gradient(135deg,#eef2ff,#f8fafc);
    font-family:'Segoe UI',sans-serif;
}

.container{
    max-width:1100px;
}

/* HEADER */
.header-card{
    background:linear-gradient(135deg,#2563eb,#4f46e5);
    color:#fff;
    border-radius:20px;
    padding:24px;
    box-shadow:0 12px 30px rgba(0,0,0,.12);
}

/* ⭐ DASHBOARD CARDS (UPDATED) */
.stat-card{
    border:none;
    border-radius:18px;
    box-shadow:0 8px 20px rgba(0,0,0,.08);
    transition: all 0.3s ease;
    cursor: pointer;
}

.stat-card:hover{
    transform: translateY(-6px) scale(1.03);
    box-shadow: 0 15px 30px rgba(0,0,0,.15);
}

/* OPTIONAL COLORS */
.stat-card:nth-child(1){
    background:#eef2ff;
}
.stat-card:nth-child(2){
    background:#fff7ed;
}
.stat-card:nth-child(3){
    background:#ecfdf5;
}
.stat-card:nth-child(4){
    background:#fef2f2;
}

/* APPOINTMENT CARDS */
.appointment-card{
    border:none;
    border-radius:16px;
    box-shadow:0 8px 20px rgba(0,0,0,.07);
    transition:.25s;
}
.appointment-card:hover{
    transform:translateY(-4px) scale(1.02);
}

/* TOAST */
.toast-box{
    position:fixed;
    top:20px;
    left:20px;
    z-index:9999;
}

.toast-item{
    background:#111;
    color:#fff;
    padding:10px 14px;
    margin-bottom:8px;
    border-radius:10px;
    font-size:14px;
    animation:fade .3s ease;
}

@keyframes fade{
    from{opacity:0;transform:translateY(-10px)}
    to{opacity:1;transform:translateY(0)}
}
</style>
</head>

<body>

<div id="root"></div>

<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="text/babel">

const {useState,useEffect}=React;

function App(){

    const [appointments,setAppointments]=useState(
        JSON.parse(localStorage.getItem("clinic")||"[]")
    );

    const [form,setForm]=useState({
        name:"",
        phone:"",
        date:"",
        time:""
    });

    const [search,setSearch]=useState("");
    const [filter,setFilter]=useState("all");
    const [editingId,setEditingId]=useState(null);
    const [toasts,setToasts]=useState([]);

    const today=new Date().toISOString().split("T")[0];

    useEffect(()=>{
        localStorage.setItem("clinic",JSON.stringify(appointments));
    },[appointments]);

    // TOAST
    const showToast=(msg)=>{
        const id=Date.now();
        setToasts([...toasts,{id,msg}]);
        setTimeout(()=>{
            setToasts(prev=>prev.filter(t=>t.id!==id));
        },2500);
    };

    // VALIDATION
    const validate=()=>{
        const phoneRegex=/^01[0-2,5]{1}[0-9]{8}$/;

        if(!form.name || !form.date || !form.time || !form.phone){
            showToast("❌ أكمل البيانات");
            return false;
        }

        if(form.date < today){
            showToast("❌ لا يمكن موعد في الماضي");
            return false;
        }

        if(!phoneRegex.test(form.phone)){
            showToast("❌ رقم غير صحيح");
            return false;
        }

        return true;
    };

    // SUBMIT
    const submit=(e)=>{
        e.preventDefault();
        if(!validate()) return;

        if(editingId){
            setAppointments(appointments.map(a=>
                a.id===editingId?{...form,id:editingId}:a
            ));
            showToast("✔ تم التعديل");
            setEditingId(null);
        }else{
            setAppointments([{...form,id:Date.now()},...appointments]);
            showToast("✔ تم الإضافة");
        }

        setForm({name:"",phone:"",date:"",time:""});
    };

    // DELETE
    const del=(id)=>{
        if(confirm("حذف الموعد؟")){
            setAppointments(appointments.filter(a=>a.id!==id));
            showToast("🗑 تم الحذف");
        }
    };

    const edit=(a)=>{
        setForm(a);
        setEditingId(a.id);
    };

    const filtered=appointments.filter(a=>{
        const matchSearch=Object.values(a).join(" ").includes(search);

        if(!matchSearch) return false;

        if(filter==="today") return a.date===today;
        if(filter==="upcoming") return a.date>today;
        if(filter==="past") return a.date<today;

        return true;
    });

    return(
        <div className="container py-4">

        {/* TOAST */}
        <div className="toast-box">
            {toasts.map(t=>(
                <div key={t.id} className="toast-item">
                    {t.msg}
                </div>
            ))}
        </div>

        {/* HEADER */}
        <div className="header-card mb-4">
            <h1>🏥 نظام إدارة العيادة الذكي</h1>
            <p>Dashboard احترافي لإدارة المواعيد</p>
        </div>

        {/* DASHBOARD */}
        <div className="row g-3 mb-4">

            <div className="col-md-3">
                <div className="card stat-card p-3">
                    <h6>إجمالي المواعيد</h6>
                    <h3>{appointments.length}</h3>
                </div>
            </div>

            <div className="col-md-3">
                <div className="card stat-card p-3">
                    <h6>اليوم</h6>
                    <h3>{appointments.filter(a=>a.date===today).length}</h3>
                </div>
            </div>

            <div className="col-md-3">
                <div className="card stat-card p-3">
                    <h6>القادمة</h6>
                    <h3>{appointments.filter(a=>a.date>today).length}</h3>
                </div>
            </div>

            <div className="col-md-3">
                <div className="card stat-card p-3">
                    <h6>المنتهية</h6>
                    <h3>{appointments.filter(a=>a.date<today).length}</h3>
                </div>
            </div>

        </div>

        {/* FORM */}
        <form className="card p-3 mb-3" onSubmit={submit}>
            <div className="row g-2">

                <div className="col-md-3">
                    <input className="form-control"
                        placeholder="اسم المريض"
                        value={form.name}
                        onChange={e=>setForm({...form,name:e.target.value})}
                    />
                </div>

                <div className="col-md-3">
                    <input className="form-control"
                        placeholder="الهاتف"
                        value={form.phone}
                        onChange={e=>setForm({...form,phone:e.target.value})}
                    />
                </div>

                <div className="col-md-3">
                    <input type="date" className="form-control"
                        value={form.date}
                        onChange={e=>setForm({...form,date:e.target.value})}
                    />
                </div>

                <div className="col-md-2">
                    <input type="time" className="form-control"
                        value={form.time}
                        onChange={e=>setForm({...form,time:e.target.value})}
                    />
                </div>

                <div className="col-md-1">
                    <button className="btn btn-primary w-100">
                        {editingId?"✔":"+"}
                    </button>
                </div>

            </div>
        </form>

        {/* SEARCH + FILTER */}
        <input className="form-control mb-2"
            placeholder="بحث..."
            value={search}
            onChange={e=>setSearch(e.target.value)}
        />

        <div className="d-flex gap-2 mb-3 flex-wrap">

            <button className={`btn ${filter==="all"?"btn-primary":"btn-outline-primary"}`}
                onClick={()=>setFilter("all")}>الكل</button>

            <button className={`btn ${filter==="today"?"btn-warning":"btn-outline-warning"}`}
                onClick={()=>setFilter("today")}>اليوم</button>

            <button className={`btn ${filter==="upcoming"?"btn-success":"btn-outline-success"}`}
                onClick={()=>setFilter("upcoming")}>القادمة</button>

            <button className={`btn ${filter==="past"?"btn-danger":"btn-outline-danger"}`}
                onClick={()=>setFilter("past")}>المنتهية</button>

        </div>

        {/* LIST */}
        <div className="row g-3">

            {filtered.map(a=>(
                <div className="col-md-6" key={a.id}>
                    <div className="card appointment-card p-3">

                        <h5>{a.name}</h5>
                        <div>{a.phone}</div>
                        <small>{a.date} - {a.time}</small>

                        <div className="mt-2 d-flex gap-2">
                            <button className="btn btn-warning btn-sm"
                                onClick={()=>edit(a)}>تعديل</button>

                            <button className="btn btn-danger btn-sm"
                                onClick={()=>del(a.id)}>حذف</button>
                        </div>

                    </div>
                </div>
            ))}

        </div>

        </div>
    );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App/>);

</script>

</body>
</html>
