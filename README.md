<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>StudentTrack - Student Records Management System</title>
<style>
:root{--navy:#14284b;--blue:#2e6fbf;--tint:#eef3fa;--ink:#1f2937;--mut:#5b6b82;--line:#d5dfee;--red:#c0392b;--grn:#1e8449}
*{box-sizing:border-box}body{margin:0;font-family:Calibri,Arial,sans-serif;color:var(--ink);background:#f6f8fc;font-size:15px}
#app{display:flex;min-height:100vh}aside{width:210px;background:var(--navy);color:#fff;padding:18px 12px;display:flex;flex-direction:column;gap:6px;flex-shrink:0}
aside h1{font-size:22px;margin:0 0 14px 8px}nav{display:flex;flex-direction:column;gap:4px;flex:1}
aside button{background:none;border:0;color:#cadcfc;text-align:left;padding:9px 12px;border-radius:8px;font:inherit;cursor:pointer}
aside nav button.on,aside nav button:hover{background:#1e3a66;color:#fff}.me{font-size:14px;padding:8px;border-top:1px solid #2c4a7a}.me small{color:#9fb3d1}.me button{display:block;margin-top:8px;border:1px solid #4a6a9f;width:100%;text-align:center}
main{flex:1;padding:24px;min-width:0}h2{margin:0;font-size:26px;color:var(--navy)}.bar{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;gap:10px;flex-wrap:wrap}
button{font:inherit;cursor:pointer}.p{background:var(--blue);color:#fff;border:0;border-radius:8px;padding:9px 16px}.p:hover{background:#245a9e}
.s{background:#fff;border:1px solid var(--line);border-radius:8px;padding:8px 14px}.filters{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:14px}
input,select{font:inherit;padding:8px 10px;border:1px solid var(--line);border-radius:8px;background:#fff;min-width:0}.filters input{flex:1;min-width:220px}
.tw{background:#fff;border:1px solid var(--line);border-radius:10px;overflow-x:auto}table{border-collapse:collapse;width:100%}
th{background:var(--navy);color:#fff;text-align:left;padding:10px 12px;font-weight:600;white-space:nowrap}td{padding:9px 12px;border-top:1px solid var(--line)}tr:nth-child(even) td{background:var(--tint)}
.act{white-space:nowrap}.act button{background:#fff;border:1px solid var(--line);border-radius:6px;padding:4px 10px;margin-right:4px}.act .d{color:var(--red);border-color:#e6b0aa}
.tag{padding:2px 10px;border-radius:12px;font-size:13px;background:#dff0e5;color:var(--grn)}.tag.Suspended{background:#fadbd8;color:var(--red)}.tag.Graduated,.tag.Withdrawn{background:#e3e8f0;color:var(--mut)}
.mut{color:var(--mut)}.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:14px;margin-bottom:20px}
.card{background:#fff;border:1px solid var(--line);border-radius:12px;padding:16px}.card b{display:block;font-size:34px;color:var(--blue)}.card span{color:var(--mut)}
.panel{background:#fff;border:1px solid var(--line);border-radius:12px;padding:18px;margin-bottom:18px}.panel h3{margin:0 0 12px;color:var(--navy)}
.row{display:flex;align-items:center;gap:10px;margin:7px 0}.row label{width:140px;flex-shrink:0;font-size:14px}.meter{flex:1;background:var(--tint);border-radius:6px;height:20px}.meter i{display:block;height:100%;background:var(--blue);border-radius:6px;min-width:2px}
dialog{border:0;border-radius:14px;padding:22px;width:min(640px,94vw);box-shadow:0 10px 40px #0005}dialog::backdrop{background:#0008}dialog h3{margin:0 0 12px;color:var(--navy)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px 14px}.grid label{display:flex;flex-direction:column;font-size:13px;color:var(--mut);gap:3px}.grid input,.grid select{color:var(--ink);font-size:15px}.full{grid-column:1/-1}
.err{color:var(--red);font-size:14px;margin-bottom:8px}.err div{margin:2px 0}.foot{display:flex;justify-content:flex-end;gap:10px;margin-top:16px}
#login{margin:8vh auto;width:min(380px,92vw);background:#fff;border-radius:16px;padding:30px;box-shadow:0 8px 30px #14284b22}#login h1{color:var(--navy);margin:0}#login input{width:100%;margin:6px 0 12px}
#toast{position:fixed;bottom:20px;right:20px;background:var(--navy);color:#fff;padding:11px 18px;border-radius:10px;opacity:0;transition:.3s;pointer-events:none}#toast.show{opacity:1}#toast.bad{background:var(--red)}
@media(max-width:700px){#app{flex-direction:column}aside{width:100%}nav{flex-direction:row;flex-wrap:wrap}.grid{grid-template-columns:1fr}}
@media print{aside,.bar button,.noprint{display:none!important}main{padding:0}body{background:#fff}}
</style></head><body><div id="app"></div><dialog id="dlg"></dialog><div id="toast"></div>
<script>
const KEY='studenttrack_db_v1';
const h=s=>{let a=0xdeadbeef,b=0x41c6ce57;for(let i=0;i<s.length;i++){const c=s.charCodeAt(i);a=Math.imul(a^c,2654435761);b=Math.imul(b^c,1597334677)}a=Math.imul(a^a>>>16,2246822507)^Math.imul(b^b>>>13,3266489909);b=Math.imul(b^b>>>16,2246822507)^Math.imul(a^a>>>13,3266489909);return(4294967296*(2097151&b)+(a>>>0)).toString(16)};
const $=id=>document.getElementById(id),esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const today=()=>new Date().toISOString().slice(0,10),uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
let db,me=null,page='dash',f={q:'',c:'',st:'',g:''},rc='';
const sName=s=>s.first+' '+s.last,crs=id=>db.courses.find(c=>c.id===id),stu=id=>db.students.find(s=>s.id===id);
const sCourses=id=>db.enrolments.filter(e=>e.sid===id).map(e=>crs(e.cid)).filter(Boolean);
const cStudents=id=>db.enrolments.filter(e=>e.cid===id).map(e=>stu(e.sid)).filter(Boolean);
function toast(m,bad){const t=$('toast');t.textContent=m;t.className='show'+(bad?' bad':'');clearTimeout(toast.t);toast.t=setTimeout(()=>t.className='',2800)}
function seed(){
 const N=[['Amina','Wanjiru','F'],['Brian','Otieno','M'],['Cynthia','Mutheu','F'],['David','Kamau','M'],['Esther','Achieng','F'],['Felix','Kiprop','M'],['Grace','Njeri','F'],['Hassan','Omar','M']];
 const courses=[['DIT101','Introduction to Programming','Mr. Njoroge'],['DIT102','Database Systems','Ms. Atieno'],['DIT103','Networking Fundamentals','Mr. Ouma'],['DIT104','Web Development','Ms. Chebet']].map((c,i)=>({id:'c'+i,code:c[0],name:c[1],instructor:c[2],duration:'1 semester'}));
 const students=N.map((n,i)=>({id:'s'+i,adm:'ADM/2026/'+String(i+1).padStart(3,'0'),first:n[0],last:n[1],gender:n[2],dob:'200'+(i%5)+'-0'+(i%9+1)+'-1'+i,phone:'07'+String(10000000+i*1111111).slice(0,8),email:n[0].toLowerCase()+'@example.com',guardian:'Guardian '+n[1],address:'Nairobi',status:i==7?'Graduated':i==5?'Suspended':'Active',created:today()}));
 const enrolments=[];students.forEach((s,i)=>{enrolments.push({id:uid()+i,sid:s.id,cid:'c'+(i%4),date:today()});if(i%2==0)enrolments.push({id:uid()+'b'+i,sid:s.id,cid:'c'+((i+1)%4),date:today()})});
 return{users:[{id:'u0',username:'admin',pw:h('admin123'),name:'System Administrator',role:'Administrator'},{id:'u1',username:'staff',pw:h('staff123'),name:'Registry Clerk',role:'Staff'}],students,courses,enrolments}}
function load(){try{db=JSON.parse(localStorage.getItem(KEY))}catch(e){db=null}if(!db||!db.students){db=seed();save()}}
function save(){try{localStorage.setItem(KEY,JSON.stringify(db))}catch(e){toast('Could not save data (browser storage blocked).',1)}}
function dlg(html){$('dlg').innerHTML=html;$('dlg').showModal()}function closeDlg(){$('dlg').close()}
function dl(name,type,txt){const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([txt],{type}));a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(a.href),1000)}
function csv(name,rows){dl(name,'text/csv;charset=utf-8','\ufeff'+rows.map(r=>r.map(x=>'"'+String(x??'').replace(/"/g,'""')+'"').join(',')).join('\r\n'))}
/* ---------- auth ---------- */
function loginHtml(){return`<form id="login" onsubmit="login(event)"><h1>StudentTrack</h1><p class="mut">Student Records Management System</p><label>Username</label><input id="lu" autofocus autocomplete="username"><label>Password</label><input id="lp" type="password" autocomplete="current-password"><div id="lerr" class="err"></div><button class="p" style="width:100%">Log in</button><p class="mut" style="font-size:13px;margin-bottom:0">Demo logins: admin / admin123 &nbsp;|&nbsp; staff / staff123</p></form>`}
function login(e){e.preventDefault();const u=db.users.find(x=>x.username===$('lu').value.trim().toLowerCase()&&x.pw===h($('lp').value));if(!u){$('lerr').textContent='Invalid username or password.';return}me=u;try{sessionStorage.setItem('stu',u.id)}catch(_){}page='dash';render()}
function logout(){me=null;try{sessionStorage.removeItem('stu')}catch(_){}render()}
const NAV=[['dash','Dashboard'],['students','Students'],['courses','Courses'],['enrol','Enrolment'],['reports','Reports'],['users','Users',1],['backup','Backup',1]];
function go(p){page=p;render()}
function render(){const a=$('app');if(!me){a.innerHTML=loginHtml();return}
 if(NAV.find(n=>n[0]===page)[2]&&me.role!=='Administrator')page='dash';
 a.innerHTML=`<aside><h1>StudentTrack</h1><nav>${NAV.filter(n=>!n[2]||me.role==='Administrator').map(n=>`<button class="${page===n[0]?'on':''}" onclick="go('${n[0]}')">${n[1]}</button>`).join('')}</nav><div class="me">${esc(me.name)}<br><small>${me.role}</small><button onclick="logout()">Log out</button></div></aside><main id="main"></main>`;
 ({dash:vDash,students:vStudents,courses:vCourses,enrol:vEnrol,reports:vReports,users:vUsers,backup:vBackup})[page]()}
/* ---------- dashboard ---------- */
function vDash(){const act=db.students.filter(s=>s.status==='Active').length,mx=Math.max(1,...db.courses.map(c=>cStudents(c.id).length));
 $('main').innerHTML=`<div class="bar"><h2>Dashboard</h2><span class="mut">Welcome, ${esc(me.name)}</span></div><div class="cards"><div class="card"><b>${db.students.length}</b><span>Total students</span></div><div class="card"><b>${act}</b><span>Active students</span></div><div class="card"><b>${db.courses.length}</b><span>Courses</span></div><div class="card"><b>${db.enrolments.length}</b><span>Enrolments</span></div></div>
 <div class="panel"><h3>Enrolment per course</h3>${db.courses.map(c=>{const n=cStudents(c.id).length;return`<div class="row"><label>${esc(c.code)} ${esc(c.name)}</label><div class="meter"><i style="width:${n/mx*100}%"></i></div><b>${n}</b></div>`}).join('')||'<span class="mut">No courses yet.</span>'}</div>
 <div class="panel"><h3>Recently registered</h3>${db.students.slice(-5).reverse().map(s=>`<div class="row"><b>${esc(sName(s))}</b><span class="mut">${esc(s.adm)} - ${s.created}</span></div>`).join('')||'<span class="mut">No students yet.</span>'}</div>`}
/* ---------- students ---------- */
function vStudents(){const opt=(a,v)=>a.map(x=>`<option ${v===x?'selected':''}>${x}</option>`).join('');
 $('main').innerHTML=`<div class="bar"><h2>Students</h2><button class="p" onclick="stuForm()">+ Add student</button></div><div class="filters"><input placeholder="Search by name or admission no." value="${esc(f.q)}" oninput="f.q=this.value;drawS()"><select onchange="f.c=this.value;drawS()"><option value="">All courses</option>${db.courses.map(c=>`<option value="${c.id}" ${f.c===c.id?'selected':''}>${esc(c.code)}</option>`).join('')}</select><select onchange="f.st=this.value;drawS()"><option value="">All statuses</option>${opt(['Active','Suspended','Graduated','Withdrawn'],f.st)}</select><select onchange="f.g=this.value;drawS()"><option value="">All genders</option>${opt(['F','M'],f.g)}</select></div>
 <div class="tw"><table><thead><tr><th>Adm. No.</th><th>Name</th><th>Gender</th><th>Phone</th><th>Courses</th><th>Status</th><th></th></tr></thead><tbody id="sb"></tbody></table></div><p id="cnt" class="mut"></p>`;drawS()}
function filt(){const q=f.q.toLowerCase();return db.students.filter(s=>(!q||(sName(s)+' '+s.adm).toLowerCase().includes(q))&&(!f.c||db.enrolments.some(e=>e.sid===s.id&&e.cid===f.c))&&(!f.st||s.status===f.st)&&(!f.g||s.gender===f.g))}
function drawS(){const r=filt();$('sb').innerHTML=r.map(s=>`<tr><td>${esc(s.adm)}</td><td>${esc(sName(s))}</td><td>${s.gender}</td><td>${esc(s.phone)}</td><td>${sCourses(s.id).map(c=>esc(c.code)).join(', ')||'-'}</td><td><span class="tag ${s.status}">${s.status}</span></td><td class="act"><button onclick="stuForm('${s.id}')">Edit</button><button class="d" onclick="delStu('${s.id}')">Delete</button></td></tr>`).join('')||'<tr><td colspan="7" class="mut">No students found.</td></tr>';$('cnt').textContent=r.length+' of '+db.students.length+' students shown'}
const fld=(k,l,v,t='text',x='')=>`<label class="${x}">${l}<input id="f_${k}" type="${t}" value="${esc(v)}"></label>`;
const sel=(k,l,v,a)=>`<label>${l}<select id="f_${k}">${a.map(o=>`<option ${o===v?'selected':''}>${o}</option>`).join('')}</select></label>`;
function stuForm(id){const s=id?stu(id):{status:'Active',gender:'F'};
 dlg(`<h3>${id?'Edit':'Add'} student</h3><div id="err" class="err"></div><div class="grid">${fld('adm','Admission No.',s.adm||'')}${sel('gender','Gender',s.gender,['F','M'])}${fld('first','First name',s.first||'')}${fld('last','Last name',s.last||'')}${fld('dob','Date of birth',s.dob||'','date')}${fld('phone','Phone (0712345678)',s.phone||'')}${fld('email','Email (optional)',s.email||'')}${fld('guardian','Guardian name',s.guardian||'')}${fld('address','Address',s.address||'','text','full')}${sel('status','Status',s.status,['Active','Suspended','Graduated','Withdrawn'])}</div><div class="foot"><button class="s" onclick="closeDlg()">Cancel</button><button class="p" onclick="saveStu('${id||''}')">Save</button></div>`)}
function saveStu(id){const v=k=>$('f_'+k).value.trim();
 const o={adm:v('adm').toUpperCase(),first:v('first'),last:v('last'),gender:v('gender'),dob:v('dob'),phone:v('phone').replace(/\s/g,''),email:v('email'),guardian:v('guardian'),address:v('address'),status:v('status')},e=[];
 if(!o.adm)e.push('Admission number is required.');else if(db.students.some(s=>s.adm===o.adm&&s.id!==id))e.push('That admission number already exists.');
 if(!o.first||!o.last)e.push('First and last names are required.');
 if(!/^(\+254|0)[17]\d{8}$/.test(o.phone))e.push('Phone must look like 0712345678 or +254712345678.');
 if(o.email&&!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(o.email))e.push('Email format is invalid.');
 if(!o.dob||o.dob>today())e.push('Enter a valid date of birth (not in the future).');
 if(!o.guardian)e.push('Guardian name is required.');
 if(e.length){$('err').innerHTML=e.map(x=>`<div>${x}</div>`).join('');return}
 if(id)Object.assign(stu(id),o);else db.students.push({id:uid(),...o,created:today()});
 save();closeDlg();toast('Student saved.');render()}
function delStu(id){const s=stu(id);if(!confirm('Delete '+sName(s)+' and their enrolments? This cannot be undone.'))return;db.students=db.students.filter(x=>x.id!==id);db.enrolments=db.enrolments.filter(e=>e.sid!==id);save();toast('Student deleted.');render()}
/* ---------- courses ---------- */
function vCourses(){$('main').innerHTML=`<div class="bar"><h2>Courses</h2><button class="p" onclick="crsForm()">+ Add course</button></div><div class="tw"><table><thead><tr><th>Code</th><th>Course name</th><th>Instructor</th><th>Duration</th><th>Students</th><th></th></tr></thead><tbody>${db.courses.map(c=>`<tr><td>${esc(c.code)}</td><td>${esc(c.name)}</td><td>${esc(c.instructor)}</td><td>${esc(c.duration)}</td><td>${cStudents(c.id).length}</td><td class="act"><button onclick="crsForm('${c.id}')">Edit</button><button class="d" onclick="delCrs('${c.id}')">Delete</button></td></tr>`).join('')||'<tr><td colspan="6" class="mut">No courses yet.</td></tr>'}</tbody></table></div>`}
function crsForm(id){const c=id?crs(id):{};dlg(`<h3>${id?'Edit':'Add'} course</h3><div id="err" class="err"></div><div class="grid">${fld('code','Course code',c.code||'')}${fld('name','Course name',c.name||'')}${fld('instructor','Instructor',c.instructor||'')}${fld('duration','Duration',c.duration||'1 semester')}</div><div class="foot"><button class="s" onclick="closeDlg()">Cancel</button><button class="p" onclick="saveCrs('${id||''}')">Save</button></div>`)}
function saveCrs(id){const v=k=>$('f_'+k).value.trim(),o={code:v('code').toUpperCase(),name:v('name'),instructor:v('instructor'),duration:v('duration')},e=[];
 if(!o.code)e.push('Course code is required.');else if(db.courses.some(c=>c.code===o.code&&c.id!==id))e.push('That course code already exists.');
 if(!o.name)e.push('Course name is required.');if(!o.instructor)e.push('Instructor is required.');
 if(e.length){$('err').innerHTML=e.map(x=>`<div>${x}</div>`).join('');return}
 if(id)Object.assign(crs(id),o);else db.courses.push({id:uid(),...o});save();closeDlg();toast('Course saved.');render()}
function delCrs(id){if(cStudents(id).length){toast('Remove the course\'s enrolments first.',1);return}if(!confirm('Delete this course?'))return;db.courses=db.courses.filter(c=>c.id!==id);save();toast('Course deleted.');render()}
/* ---------- enrolment ---------- */
function vEnrol(){const st=db.students.filter(s=>s.status==='Active');
 $('main').innerHTML=`<div class="bar"><h2>Enrolment</h2></div><div class="panel"><h3>Enrol a student in a course</h3><div class="filters"><select id="es"><option value="">Select student</option>${st.map(s=>`<option value="${s.id}">${esc(s.adm)} - ${esc(sName(s))}</option>`).join('')}</select><select id="ec"><option value="">Select course</option>${db.courses.map(c=>`<option value="${c.id}">${esc(c.code)} - ${esc(c.name)}</option>`).join('')}</select><button class="p" onclick="doEnrol()">Enrol</button></div><p class="mut" style="margin:0">Only students with Active status can be enrolled.</p></div>
 <div class="tw"><table><thead><tr><th>Adm. No.</th><th>Student</th><th>Course</th><th>Date</th><th></th></tr></thead><tbody>${db.enrolments.map(e=>({e,s:stu(e.sid),c:crs(e.cid)})).filter(x=>x.s&&x.c).map(x=>`<tr><td>${esc(x.s.adm)}</td><td>${esc(sName(x.s))}</td><td>${esc(x.c.code)} ${esc(x.c.name)}</td><td>${x.e.date}</td><td class="act"><button class="d" onclick="unenrol('${x.e.id}')">Remove</button></td></tr>`).join('')||'<tr><td colspan="5" class="mut">No enrolments yet.</td></tr>'}</tbody></table></div>`}
function doEnrol(){const s=$('es').value,c=$('ec').value;if(!s||!c){toast('Select a student and a course.',1);return}if(db.enrolments.some(e=>e.sid===s&&e.cid===c)){toast('Student is already enrolled in that course.',1);return}db.enrolments.push({id:uid(),sid:s,cid:c,date:today()});save();toast('Student enrolled.');render()}
function unenrol(id){if(!confirm('Remove this enrolment?'))return;db.enrolments=db.enrolments.filter(e=>e.id!==id);save();toast('Enrolment removed.');render()}
/* ---------- reports ---------- */
function repRows(){return(rc?cStudents(rc):db.students).map(s=>[s.adm,sName(s),s.gender,s.phone,s.guardian,s.status])}
function vReports(){const cnt=(k,v)=>db.students.filter(s=>s[k]===v).length;
 $('main').innerHTML=`<div class="bar"><h2>Reports</h2><span class="noprint"><button class="s" onclick="window.print()">Print</button> <button class="p" onclick="expRep()">Export CSV</button></span></div>
 <div class="panel"><h3>Class list</h3><div class="filters noprint"><select onchange="rc=this.value;vReports()"><option value="">All students</option>${db.courses.map(c=>`<option value="${c.id}" ${rc===c.id?'selected':''}>${esc(c.code)} - ${esc(c.name)}</option>`).join('')}</select></div><p class="mut">${rc?esc(crs(rc).code+' '+crs(rc).name):'All students'} - generated ${today()}</p><div class="tw"><table><thead><tr><th>Adm. No.</th><th>Name</th><th>Gender</th><th>Phone</th><th>Guardian</th><th>Status</th></tr></thead><tbody>${repRows().map(r=>`<tr>${r.map(x=>`<td>${esc(x)}</td>`).join('')}</tr>`).join('')||'<tr><td colspan="6" class="mut">No students.</td></tr>'}</tbody></table></div></div>
 <div class="panel"><h3>Summary</h3><div class="cards"><div class="card"><b>${db.students.length}</b><span>Total students</span></div><div class="card"><b>${cnt('gender','F')}/${cnt('gender','M')}</b><span>Female / Male</span></div><div class="card"><b>${cnt('status','Active')}</b><span>Active</span></div><div class="card"><b>${db.students.length-cnt('status','Active')}</b><span>Not active</span></div></div>
 <div class="tw"><table><thead><tr><th>Course</th><th>Students enrolled</th></tr></thead><tbody>${db.courses.map(c=>`<tr><td>${esc(c.code)} ${esc(c.name)}</td><td>${cStudents(c.id).length}</td></tr>`).join('')}</tbody></table></div></div>`}
function expRep(){csv('studenttrack-report-'+today()+'.csv',[['Admission No','Name','Gender','Phone','Guardian','Status'],...repRows()]);toast('Report exported.')}
/* ---------- users (admin) ---------- */
function vUsers(){$('main').innerHTML=`<div class="bar"><h2>Users</h2><button class="p" onclick="usrForm()">+ Add user</button></div><div class="tw"><table><thead><tr><th>Username</th><th>Name</th><th>Role</th><th></th></tr></thead><tbody>${db.users.map(u=>`<tr><td>${esc(u.username)}</td><td>${esc(u.name)}</td><td>${u.role}</td><td class="act">${u.id===me.id?'<span class="mut">you</span>':`<button class="d" onclick="delUsr('${u.id}')">Delete</button>`}</td></tr>`).join('')}</tbody></table></div>`}
function usrForm(){dlg(`<h3>Add user</h3><div id="err" class="err"></div><div class="grid">${fld('un','Username','')}${fld('nm','Full name','')}${fld('pw','Password (min 6 characters)','','password')}${sel('role','Role','Staff',['Staff','Administrator'])}</div><div class="foot"><button class="s" onclick="closeDlg()">Cancel</button><button class="p" onclick="saveUsr()">Save</button></div>`)}
function saveUsr(){const v=k=>$('f_'+k).value.trim(),un=v('un').toLowerCase(),e=[];
 if(!/^[a-z0-9._-]{3,}$/.test(un))e.push('Username needs 3+ letters, numbers, dots or dashes.');else if(db.users.some(u=>u.username===un))e.push('That username is taken.');
 if(!v('nm'))e.push('Full name is required.');if($('f_pw').value.length<6)e.push('Password must be at least 6 characters.');
 if(e.length){$('err').innerHTML=e.map(x=>`<div>${x}</div>`).join('');return}
 db.users.push({id:uid(),username:un,pw:h($('f_pw').value),name:v('nm'),role:v('role')});save();closeDlg();toast('User added.');render()}
function delUsr(id){if(!confirm('Delete this user?'))return;db.users=db.users.filter(u=>u.id!==id);save();toast('User deleted.');render()}
/* ---------- backup (admin) ---------- */
function vBackup(){$('main').innerHTML=`<div class="bar"><h2>Backup and restore</h2></div><div class="panel"><h3>Export backup</h3><p class="mut">Data is stored in this browser on this computer. Export a backup file regularly and keep a copy on a flash disk.</p><button class="p" onclick="expBk()">Download backup (.json)</button></div><div class="panel"><h3>Restore from backup</h3><input type="file" id="bkf" accept=".json"> <button class="s" onclick="impBk()">Restore</button></div><div class="panel"><h3>Reset</h3><p class="mut">Replaces all data with the sample data (8 students, 4 courses, 2 users).</p><button class="s" style="color:var(--red)" onclick="resetDb()">Reset to sample data</button></div>`}
function expBk(){dl('studenttrack-backup-'+today()+'.json','application/json',JSON.stringify(db,null,2));toast('Backup downloaded.')}
function impBk(){const fl=$('bkf').files[0];if(!fl){toast('Choose a backup file first.',1);return}const r=new FileReader();r.onload=()=>{try{const d=JSON.parse(r.result);if(!['users','students','courses','enrolments'].every(k=>Array.isArray(d[k]))||!d.users.some(u=>u.role==='Administrator'))throw 0;if(!confirm('Replace ALL current data with this backup?'))return;db=d;save();me=db.users.find(u=>u.id===me.id)||db.users[0];toast('Backup restored.');render()}catch(e){toast('That is not a valid StudentTrack backup.',1)}};r.readAsText(fl)}
function resetDb(){if(!confirm('Replace all data with sample data?'))return;const id=me.id;db=seed();save();me=db.users.find(u=>u.id===id)||db.users[0];toast('Sample data restored.');render()}
load();try{const id=sessionStorage.getItem('stu');me=db.users.find(u=>u.id===id)||null}catch(_){}render();
</script></body></html>
