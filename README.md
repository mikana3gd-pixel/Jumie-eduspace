# Jumie-eduspace
import React, { useEffect, useMemo, useState } from 'react';
import { BookOpen, PenLine, ClipboardCheck, Trophy, MessageCircle, Bell, LogOut, Plus, Sparkles, Users, GraduationCap, Heart, Send, Eye, Award, ChevronRight, Home, Target, UserPlus, Trash2, CalendarCheck, Book, User, Phone, Mail, ExternalLink } from 'lucide-react';

type Role='teacher'|'student'|'parent';
type User={id?:string;name:string;username:string;role:Role;grade:string;group:string;groupKey:string;childName?:string;childId?:string};
type Lesson={id:string;title:string;subject:string;grade:string;group:string;groupKey:string;content:string;emoji:string;minutes:number;author?:string;videoUrl?:string};
type Homework={id:string;title:string;subject:string;grade:string;group:string;groupKey:string;desc:string;deadline:string;emoji:string};
type TestQ={q:string;options:string[];answer:number;grade?:string;group?:string;groupKey?:string};
type Submission={id:string;student:string;homework:string;answer:string;score:number|null;comment:string;date:string};
type StudentRec={id:string;name:string;grade:string;group:string;groupKey:string;userId?:string;username?:string};
type AttendanceStatus='present'|'absent'|'sick'|'excused';
type AttendanceRec={id:string;studentId:string;studentName:string;grade:string;group:string;groupKey:string;date:string;subject:string;status:AttendanceStatus};
type PrivateMsg={from:string;fromUsername:string;fromRole:string;threadId:string;text:string;time:string};
type GradeRec={id:string;studentId?:string;studentName:string;grade:string;group:string;groupKey:string;subject:string;score:number;comment:string;date:string;teacher?:string};
type Textbook={id:string;title:string;subject:string;grade:string;group:string;groupKey:string;desc:string;link?:string};
type TeacherProfile={fullName:string;phone:string;gmail:string};

const SUBJECTS=['Монгол хэл','Уран зохиол','Монгол бичиг'];
const GRADES=['6','7','8','9'];
const GROUPS=['а','б','в'];
const ALL_GROUP_KEYS = GRADES.flatMap(g=>GROUPS.map(gr=>`${g}${gr}`));
const NOTICES=[
 {title:'📣 Эцэг эхийн хурал',text:'12-р сарын 10-нд 18:00 цагт 6-р ангийн эцэг эхийн хурал болно.',time:'Өнөөдөр'},
 {title:'🌸 Яруу найргийн өдөр',text:'12-р сарын 12-нд шүлэг уншлагын тэмцээн болно. Бүртгэл нээлттэй.',time:'Өчигдөр'},
 {title:'📚 Номын сан',text:'Шинэ монгол үлгэрийн номууд номын санд ирлээ.',time:'2 хоногийн өмнө'},
];
const ATTENDANCE_STATUSES:{key:AttendanceStatus;label:string;emoji:string}[]=[
 {key:'present',label:'Ирсэн',emoji:'✅'},
 {key:'absent',label:'Тасалсан',emoji:'❌'},
 {key:'sick',label:'Өвчтэй',emoji:'🤒'},
 {key:'excused',label:'Чөлөөтэй',emoji:'📝'},
];
const STATUS_LABEL:Record<AttendanceStatus,string>={present:'✅ Ирсэн',absent:'❌ Тасалсан',sick:'🤒 Өвчтэй',excused:'📝 Чөлөөтэй'};

async function api(action:string,args:any){
  const r=await fetch("actions",{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({action,args})});
  const j=await r.json().catch(()=>({}));
  if(!r.ok||j.error) throw new Error(j.error||('Алдаа: '+r.status));
  return j.data;
}
function Petals(){ return <div className="pointer-events-none fixed inset-0 overflow-hidden z-0 max-w-full" aria-hidden="true">{Array.from({length:12}).map((_,i)=>(<span key={i} className="petal inline-block max-w-[32px]" style={{left:`${(i*47)%88}%`,animationDuration:`${8+(i%6)*2}s`,animationDelay:`${-i*1.3}s`,fontSize:14+(i%3)*4}}>🌸</span>))}</div> }
function Pill({children}:{children:React.ReactNode}){ return <span className="inline-flex items-center gap-1 rounded-full bg-[#FFD6E8] px-3 py-1 text-xs font-extrabold text-[#C9184A]">{children}</span> }
function Card({children,className=''}:{children:React.ReactNode;className?:string}){ return <div className={`rounded-[28px] border border-[#FFD6E8] bg-[var(--surface)] p-4 shadow-[0_10px_28px_rgba(255,92,138,.12)] card-hover ${className}`}>{children}</div> }

export default function App(){
 const [user,setUser]=useState<User|null>(null);
 const [authTab,setAuthTab]=useState<'login'|'register'>('login');
 const [loginRole,setLoginRole]=useState<Role>('student');
 const [loginUsername,setLoginUsername]=useState('');
 const [loginPassword,setLoginPassword]=useState('');
 const [regRole,setRegRole]=useState<Role>('student');
 const [regName,setRegName]=useState('');
 const [regUsername,setRegUsername]=useState('');
 const [regPassword,setRegPassword]=useState('');
 const [regConfirm,setRegConfirm]=useState('');
 const [regGrade,setRegGrade]=useState('6');
 const [regGroup,setRegGroup]=useState('а');
 const [regChild,setRegChild]=useState('');

 const [view,setView]=useState('today');
 const [lessons,setLessons]=useState<Lesson[]>([]);
 const [homeworks,setHomeworks]=useState<Homework[]>([]);
 const [tests,setTests]=useState<TestQ[]>([]);
 const [subs,setSubs]=useState<Submission[]>([]);
 const [students,setStudents]=useState<StudentRec[]>([]);
 const [attendance,setAttendance]=useState<AttendanceRec[]>([]);
 const [privateChat,setPrivateChat]=useState<PrivateMsg[]>([]);
 const [selectedLesson,setSelectedLesson]=useState<Lesson|null>(null);
 const [answers,setAnswers]=useState<Record<number,number>>({});
 const [checked,setChecked]=useState(false);
 const [hwAnswers,setHwAnswers]=useState<Record<string,string>>({});
 const [doneHw,setDoneHw]=useState<Set<string>>(new Set());
 const [stars,setStars]=useState(0);
 const [privateText,setPrivateText]=useState('');
 const [privateThread,setPrivateThread]=useState('');
 const [classChat,setClassChat]=useState<{from:string;text:string;time:string;grade:string;group?:string;groupKey?:string}[]>([]);
 const [classChatText,setClassChatText]=useState('');
 const [teacherChatGroup,setTeacherChatGroup]=useState('6а');
 const [notice,setNotice]=useState('');
 const [toast,setToast]=useState('');
 const [loading,setLoading]=useState(false);
 const [authLoading,setAuthLoading]=useState(false);
 const [newLesson,setNewLesson]=useState({title:'',subject:'Монгол хэл',grade:'6',group:'а',content:'',videoUrl:''});
 const [newTest,setNewTest]=useState({q:'',o1:'',o2:'',o3:'',o4:'',correct:0,grade:'6',group:'а'});
 const [newHw,setNewHw]=useState({title:'',subject:'Монгол хэл',grade:'6',group:'а',desc:'',deadline:'2026-12-08'});
 const [gradeInputs,setGradeInputs]=useState<Record<string,{score:string;comment:string}>>({});

 // Students + attendance (teacher only)
 const [newStudent,setNewStudent]=useState({name:'',grade:'6',group:'а'});
 const [attendanceGroup,setAttendanceGroup]=useState('6а');
 const [attendanceDate,setAttendanceDate]=useState(()=>new Date().toISOString().slice(0,10));
 const [attendanceSubject,setAttendanceSubject]=useState('Монгол хэл');
 const [attendanceDraft,setAttendanceDraft]=useState<Record<string,AttendanceStatus>>({});
 const [attendanceResult,setAttendanceResult]=useState('');
 const [attendanceHistoryGroup,setAttendanceHistoryGroup]=useState('all');
 const [registeredUsers,setRegisteredUsers]=useState<any[]>([]);
 const [notices,setNotices]=useState<{id?:string;title:string;text:string;time:string;author?:string}[]>([]);
 const [newNotice,setNewNotice]=useState({title:'',text:''});
 const [grades,setGrades]=useState<GradeRec[]>([]);
 const [textbooks,setTextbooks]=useState<Textbook[]>([]);
 const [teacherProfile,setTeacherProfile]=useState<TeacherProfile|null>(null);
 const [teacherProfileId,setTeacherProfileId]=useState('');
 const [newTextbook,setNewTextbook]=useState({title:'',subject:'Монгол хэл',grade:'6',group:'а',desc:'',link:''});
 const [teacherForm,setTeacherForm]=useState({fullName:'',phone:'',gmail:''});
 const [teacherResult,setTeacherResult]=useState('');
 const [pendingTextbookDelete,setPendingTextbookDelete]=useState<Textbook|null>(null);
 const [gradeGroup,setGradeGroup]=useState('6а');
 const [gradeStudentId,setGradeStudentId]=useState('');
 const [gradeSubject,setGradeSubject]=useState('Монгол хэл');
 const [gradeScore,setGradeScore]=useState('');
 const [gradeComment,setGradeComment]=useState('');
 const [gradeResult,setGradeResult]=useState('');
 const [pendingDelete,setPendingDelete]=useState<StudentRec|null>(null);
 // Parent login via child's password
 const [parentGrade,setParentGrade]=useState('6');
 const [parentGroup,setParentGroup]=useState('а');
 const [parentChildId,setParentChildId]=useState('');
 const [parentChildPassword,setParentChildPassword]=useState('');

 useEffect(()=>{ (async()=>{ try{
   const [l,h,t,s,cc,st,at,pc,ru,nt,gr,tb,tp]=await Promise.all([
     api("records.list",{collection:"sakura_lessons"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_homeworks"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_tests"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_submissions"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_class_chat"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_students"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_attendance"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_private_chat"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_users"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_notices"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_grades"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_textbooks"}).catch(()=>({records:[]})),
     api("records.list",{collection:"sakura_teacher_profile"}).catch(()=>({records:[]})),
   ]);
   if(l.records?.length) setLessons(l.records.map((r:any)=>r.value));
   if(h.records?.length) setHomeworks(h.records.map((r:any)=>r.value));
   if(t.records?.length) setTests(t.records.map((r:any)=>r.value));
   if(s.records?.length) setSubs(s.records.map((r:any)=>({id:r.id,...r.value})));
   if(cc.records?.length) setClassChat(cc.records.map((r:any)=>r.value));
   if(st.records?.length) setStudents(st.records.map((r:any)=>({id:r.id,...r.value})));
   if(at.records?.length) setAttendance(at.records.map((r:any)=>({id:r.id,...r.value})));
   if(pc.records?.length) setPrivateChat(pc.records.map((r:any)=>r.value));
   if(ru.records?.length) setRegisteredUsers(ru.records.map((r:any)=>({id:r.id,...r.value})));
   if(nt.records?.length) setNotices(nt.records.map((r:any)=>({id:r.id,...r.value})));
   if(gr.records?.length) setGrades(gr.records.map((r:any)=>({id:r.id,...r.value})));
   if(tb.records?.length) setTextbooks(tb.records.map((r:any)=>({id:r.id,...r.value})));
   if(tp.records?.length){ const first=tp.records[0]; const val={fullName:first.value?.fullName||'',phone:first.value?.phone||'',gmail:first.value?.gmail||''}; setTeacherProfileId(first.id); setTeacherProfile(val); setTeacherForm(val); }
 }catch{} })(); },[]);
 useEffect(()=>{ if(user) return; if(authTab!=='login') return; (async()=>{ try{ const data:any=await api("records.list",{collection:"sakura_users"}).catch(()=>({records:[]})); if(data.records?.length) setRegisteredUsers(data.records.map((r:any)=>({id:r.id,...r.value}))); }catch{} })(); },[authTab,loginRole,user]);

 const myGroupKey = user ? user.groupKey : '';
 const lessonsFiltered = useMemo(()=>{
   if(!user) return lessons;
   if(user.role==='teacher') return lessons;
   return lessons.filter(l=> l.groupKey ? l.groupKey===user.groupKey : false);
 },[lessons,user]);
 const homeworksFiltered = useMemo(()=>{
   if(!user) return homeworks;
   if(user.role==='teacher') return homeworks;
   return homeworks.filter(h=> h.groupKey ? h.groupKey===user.groupKey : false);
 },[homeworks,user]);
 const testsFiltered = useMemo(()=>{
   if(!user) return tests;
   if(user.role==='teacher') return tests;
   return tests.filter(t=> t.groupKey ? t.groupKey===user.groupKey : false);
 },[tests,user]);
 const textbooksFiltered = useMemo(()=>{
   if(!user) return textbooks;
   if(user.role==='teacher') return textbooks;
   return textbooks.filter(t=> t.groupKey ? t.groupKey===user.groupKey : false);
 },[textbooks,user]);
 const chatFiltered = useMemo(()=>{
   if(!user) return [];
   if(user.role==='teacher') return classChat.filter(m=> (m.groupKey||`${m.grade}${m.group||''}`)===teacherChatGroup);
   return classChat.filter(m=> (m.groupKey||`${m.grade}${m.group||''}`)===user.groupKey);
 },[classChat,user,teacherChatGroup]);
 const filteredLessons=lessonsFiltered;
 const filteredHw=homeworksFiltered;
 const score = useMemo(()=> checked ? Object.entries(answers).filter(([k,v])=>testsFiltered[Number(k)]?.answer===v).length : 0, [checked,answers,testsFiltered]);

 // Attendance helpers
 const myAttendance = useMemo(()=>{
   if(!user || user.role!=='student') return [];
   return attendance.filter(a=>a.studentName===user.name && a.groupKey===user.groupKey);
 },[attendance,user]);
 const childAttendance = useMemo(()=>{
   if(!user || user.role!=='parent' || !user.childName) return [];
   return attendance.filter(a=>a.studentName===user.childName && a.groupKey===user.groupKey);
 },[attendance,user]);
 const registeredStudentRecs = useMemo(()=> registeredUsers.filter((u:any)=>u.role==='student').map((u:any)=>({id:`reg-${u.id}`,name:u.name,grade:u.grade||'',group:u.group||'',groupKey:u.groupKey||`${u.grade||''}${u.group||''}`,userId:u.id,username:u.username}) as StudentRec),[registeredUsers]);
 const parentChildOptions = useMemo(()=> registeredUsers.filter((u:any)=>u.role==='student' && String(u.grade)===parentGrade && String(u.group)===parentGroup),[registeredUsers,parentGrade,parentGroup]);
 const attendanceGroupStudents = useMemo(()=>{
   const seen=new Set<string>();
   const merged:StudentRec[]=[];
   [...registeredStudentRecs,...students].forEach(s=>{
     const key=`${String(s.name||'').trim().toLowerCase()}|${s.groupKey}`;
     if(seen.has(key)) return;
     seen.add(key);
     merged.push(s);
   });
   return merged.filter(s=>s.groupKey===attendanceGroup).sort((a,b)=>a.name.localeCompare(b.name));
 },[registeredStudentRecs,students,attendanceGroup]);
 const managedStudents = useMemo(()=>{
   const seen=new Set<string>();
   const merged:StudentRec[]=[];
   [...registeredStudentRecs,...students].forEach(s=>{
     const key=`${String(s.name||'').trim().toLowerCase()}|${s.groupKey}`;
     if(seen.has(key)) return;
     seen.add(key);
     merged.push(s);
   });
   return merged.sort((a,b)=>a.groupKey.localeCompare(b.groupKey)||a.name.localeCompare(b.name));
 },[registeredStudentRecs,students]);
 const myGrades = useMemo(()=>{
   if(!user || user.role!=='student') return [];
   return grades.filter(g=> (user.id && g.studentId===`reg-${user.id}`) || g.studentId===user.id || (g.studentName===user.name && g.groupKey===user.groupKey));
 },[grades,user]);
 const childGrades = useMemo(()=>{
   if(!user || user.role!=='parent' || !user.childName) return [];
   return grades.filter(g=> (user.childId && g.studentId===`reg-${user.childId}`) || g.studentId===user.childId || (g.studentName===user.childName && g.groupKey===user.groupKey));
 },[grades,user]);
 const gradeEntryStudents = useMemo(()=> managedStudents.filter(s=>s.groupKey===gradeGroup).sort((a,b)=>a.name.localeCompare(b.name)),[managedStudents,gradeGroup]);
 const attendanceHistory = useMemo(()=>{
   const list = attendanceHistoryGroup==='all' ? attendance : attendance.filter(a=>a.groupKey===attendanceHistoryGroup);
   return [...list].sort((a,b)=> b.date.localeCompare(a.date) || a.studentName.localeCompare(b.studentName));
 },[attendance,attendanceHistoryGroup]);
 const privateThreads = useMemo(()=>{
   const map=new Map<string,PrivateMsg>();
   privateChat.forEach(m=>{ map.set(m.threadId,m); });
   return Array.from(map.entries()).map(([threadId,last])=>({threadId,last,from:last.from}));
 },[privateChat]);
 const myPrivateChat = useMemo(()=>{
   if(!user) return [];
   if(user.role==='teacher') return privateChat.filter(m=>m.threadId===privateThread);
   return privateChat.filter(m=>m.threadId===user.username);
 },[privateChat,user,privateThread]);

 // Keep draft in sync with saved attendance for the selected group/date/subject
 useEffect(()=>{
   const next:Record<string,AttendanceStatus>={};
   attendanceGroupStudents.forEach(st=>{
     const found=attendance.find(a=>a.studentId===st.id && a.date===attendanceDate && a.subject===attendanceSubject);
     if(found) next[st.id]=found.status;
   });
   setAttendanceDraft(next);
 // eslint-disable-next-line react-hooks/exhaustive-deps
 },[attendanceGroup,attendanceDate,attendanceSubject,attendance,attendanceGroupStudents]);

 function showMsg(m:string){ setToast(m); setTimeout(()=>setToast(''),4200); }
 function attendanceTotals(list:AttendanceRec[]){
   return {
     total:list.length,
     present:list.filter(a=>a.status==='present').length,
     absent:list.filter(a=>a.status==='absent').length,
     sick:list.filter(a=>a.status==='sick').length,
     excused:list.filter(a=>a.status==='excused').length,
   };
 }

 async function handleRegister(e?:React.FormEvent){
   if(e) e.preventDefault();
   if(!regName.trim()){ showMsg('Бүтэн нэрээ бичээрэй 🌸'); return; }
   if(!regUsername.trim()){ showMsg('Нэвтрэх нэр үүсгээрэй'); return; }
   if(regPassword.length<4){ showMsg('Нууц үг хамгийн багадаа 4 тэмдэгт байх ёстой'); return; }
   if(regPassword!==regConfirm){ showMsg('Нууц үг давталт таарахгүй байна'); return; }
   if(regRole!=='teacher'){
     if(!regGrade||!regGroup){ showMsg('Анги, бүлгээ сонгоно уу'); return; }
   }
   if(regRole==='parent' && !regChild.trim()){ showMsg('Хүүхдийн нэрээ бичээрэй'); return; }
   setAuthLoading(true);
   try{
     const data:any = await api("records.list",{collection:"sakura_users"}).catch(()=>({records:[]}));
     const users = (data.records||[]).map((r:any)=>r.value);
     if(regRole==='teacher' && users.some((u:any)=>u.role==='teacher')){
       showMsg('Тус сайтад ганцхан багш нэвтрэх эрхтэй. Багш аль хэдийн бүртгэгдсэн байна.'); setAuthLoading(false); return;
     }
     if(users.some((u:any)=>u.role===regRole && u.username===regUsername.trim())){
       showMsg('Энэ нэвтрэх нэр аль хэдийн бүртгэгдсэн байна. Өөр нэр сонгоно уу.'); setAuthLoading(false); return;
     }
     const groupKey = regRole==='teacher' ? '' : `${regGrade}${regGroup}`;
     const newUser:User={name:regName.trim(),username:regUsername.trim(),role:regRole,grade:regRole==='teacher'?'':regGrade,group:regRole==='teacher'?'':regGroup,groupKey,childName:regRole==='parent'?regChild.trim():undefined};
     await api("records.create",{collection:"sakura_users",value:{...newUser,password:regPassword}});
     showMsg('Амжилттай бүртгүүллээ! Одоо нэвтрэх нэр, нууц үгээрээ нэвтэрнэ үү 🌸');
     setAuthTab('login');
     setLoginRole(regRole);
     setLoginUsername(regUsername.trim());
     setLoginPassword('');
     setRegPassword(''); setRegConfirm('');
   }catch(err:any){
     showMsg('Бүртгэл хадгалагдсангүй. Дахин оролдоно уу.');
   } finally{ setAuthLoading(false); }
 }

 async function handleLogin(e?:React.FormEvent){
   if(e) e.preventDefault();
   setAuthLoading(true);
   try{
     const data:any = await api("records.list",{collection:"sakura_users"});
     const users = (data.records||[]).map((r:any)=>({id:r.id,...r.value}));
     setRegisteredUsers(users);
     if(loginRole==='parent'){
       const child:any = users.find((u:any)=>String(u.id)===String(parentChildId) && u.role==='student');
       if(!child){ showMsg('Хүүхдээ сонгоно уу'); setAuthLoading(false); return; }
       if(!parentChildPassword){ showMsg('Хүүхдийн нууц үгээ оруулна уу'); setAuthLoading(false); return; }
       if(child.password!==parentChildPassword){
         showMsg('Хүүхдийн нууц үг буруу байна. Дахин оролдоно уу.'); setAuthLoading(false); return;
       }
       const u:User={name:`${child.name} — эцэг эх`,username:`parent_${child.username||child.id}`,role:'parent',grade:child.grade||'',group:child.group||'',groupKey:child.groupKey||`${child.grade||''}${child.group||''}`,childName:child.name,childId:String(child.id)};
       setUser(u);
       setView('child');
       setParentChildPassword('');
       showMsg(`Сайн байна уу! 🌸 ${child.name}-ийн ирц, дүнг харж байна.`);
       setAuthLoading(false); return;
     }
   if(!loginUsername.trim()){ showMsg('Нэвтрэх нэрээ бичээрэй'); setAuthLoading(false); return; }
   if(!loginPassword){ showMsg('Нууц үгээ оруулна уу'); setAuthLoading(false); return; }
     const found = users.find((u:any)=>u.role===loginRole && u.username===loginUsername.trim() && u.password===loginPassword);
     if(!found){
       showMsg('Нэвтрэх нэр эсвэл нууц үг буруу байна. Эхлээд бүртгүүлсэн эсэхээ шалгана уу.');
       setAuthLoading(false); return;
     }
     const u:User={id:found.id,name:found.name,username:found.username,role:found.role,grade:found.grade||'',group:found.group||'',groupKey:found.groupKey||'',childName:found.childName};
     setUser(u);
     setView(u.role==='teacher'?'dashboard':u.role==='parent'?'child':'today');
     if(u.role==='teacher') setTeacherChatGroup('6а');
     showMsg(`Сайн байна уу, ${u.name}! 🌸`);
   }catch{
     showMsg('Нэвтрэхэд алдаа гарлаа. Сүлжээгээ шалгаад дахин оролдоно уу.');
   } finally{ setAuthLoading(false); }
 }
 function logout(){ setUser(null); setView('today'); setAuthTab('login'); setLoginPassword(''); }

 async function addLesson(e:React.FormEvent){ e.preventDefault(); if(!newLesson.title||!newLesson.content){ showMsg('Гарчиг, агуулгаа бичээрэй'); return; } if(newLesson.videoUrl.trim() && !/^https?:\/\//i.test(newLesson.videoUrl.trim())){ showMsg('Видео холбоос нь https:// гэж эхэлсэн холбоос байх ёстой'); return; } const groupKey=`${newLesson.grade}${newLesson.group}`; const item:Lesson={id:'n'+Date.now(),title:newLesson.title,subject:newLesson.subject,grade:newLesson.grade,group:newLesson.group,groupKey,content:newLesson.content,emoji:'🌸',minutes:25,author:user?.name||'Багш',videoUrl:newLesson.videoUrl.trim()||undefined}; setLoading(true); try{ await api("records.create",{collection:"sakura_lessons",value:item}); setLessons(p=>[item,...p]); showMsg(`Хичээл ${groupKey} бүлэгт нэмэгдлээ! 🌸`); setNewLesson({title:'',subject:'Монгол хэл',grade:'6',group:'а',content:'',videoUrl:''}); }catch(err:any){ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function saveGrade(e:React.FormEvent){ e.preventDefault(); const selected = gradeEntryStudents.find(s=>s.id===gradeStudentId) || gradeEntryStudents[0]; if(!selected){ showMsg('Энэ бүлэгт сурагч алга'); return; } const val=Number(gradeScore); if(Number.isNaN(val)||val<0||val>100){ showMsg('0–100 хооронд дүн оруулна уу'); return; } const item:GradeRec={id:'gr'+Date.now(),studentId:selected.id,studentName:selected.name,grade:selected.grade,group:selected.group,groupKey:selected.groupKey,subject:gradeSubject,score:val,comment:gradeComment.trim(),date:new Date().toISOString().slice(0,10),teacher:user?.name||'Багш'}; setLoading(true); setGradeResult(''); try{ const created:any=await api("records.create",{collection:"sakura_grades",value:item}); setGrades(p=>[{...item,id:created?.id||item.id},...p]); setGradeResult(`Дүн хадгалагдлаа: ${selected.name} • ${gradeSubject} • ${val}`); showMsg('Дүн хадгалагдлаа! ⭐'); setGradeScore(''); setGradeComment(''); }catch{ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function saveTeacherProfile(e:React.FormEvent){ e.preventDefault(); if(!teacherForm.fullName.trim()){ showMsg('Овог нэрээ бичээрэй'); return; } if(teacherForm.gmail.trim() && !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(teacherForm.gmail.trim())){ showMsg('Gmail хаягаа зөв бичээрэй'); return; } const value:TeacherProfile={fullName:teacherForm.fullName.trim(),phone:teacherForm.phone.trim(),gmail:teacherForm.gmail.trim()}; setLoading(true); setTeacherResult(''); try{ if(teacherProfileId){ await api("records.replace",{collection:"sakura_teacher_profile",id:teacherProfileId,value}); } else { const created:any=await api("records.create",{collection:"sakura_teacher_profile",value}); if(created?.id) setTeacherProfileId(created.id); } setTeacherProfile(value); setTeacherResult('Багшийн мэдээлэл хадгалагдлаа! ✅'); showMsg('Багшийн мэдээлэл хадгалагдлаа! ✅'); }catch{ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function addTextbook(e:React.FormEvent){ e.preventDefault(); if(!newTextbook.title.trim()){ showMsg('Сурах бичгийн нэрээ бичээрэй'); return; } if(!newTextbook.desc.trim()){ showMsg('Тайлбараа бичээрэй'); return; } if(newTextbook.link.trim() && !/^https?:\/\//i.test(newTextbook.link.trim())){ showMsg('Холбоос нь https:// гэж эхэлсэн холбоос байх ёстой'); return; } const groupKey=`${newTextbook.grade}${newTextbook.group}`; const item:Textbook={id:'tb'+Date.now(),title:newTextbook.title.trim(),subject:newTextbook.subject,grade:newTextbook.grade,group:newTextbook.group,groupKey,desc:newTextbook.desc.trim(),link:newTextbook.link.trim()||undefined}; setLoading(true); try{ const created:any=await api("records.create",{collection:"sakura_textbooks",value:item}); setTextbooks(p=>[{...item,id:created?.id||item.id},...p]); showMsg(`Сурах бичиг ${groupKey} бүлэгт нэмэгдлээ! 📚`); setNewTextbook({title:'',subject:'Монгол хэл',grade:'6',group:'а',desc:'',link:''}); }catch{ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function confirmDeleteTextbook(){ const tbItem=pendingTextbookDelete; if(!tbItem) return; setLoading(true); try{ await api("records.delete",{collection:"sakura_textbooks",id:tbItem.id}); setTextbooks(p=>p.filter(x=>x.id!==tbItem.id)); setPendingTextbookDelete(null); showMsg('Сурах бичиг устгагдлаа'); }catch{ showMsg('Устгалт түр боломжгүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function addTest(e:React.FormEvent){ e.preventDefault(); if(!newTest.q||!newTest.o1||!newTest.o2||!newTest.o3||!newTest.o4){ showMsg('Асуулт, 4 сонголтоо бүрэн бичээрэй'); return; } const groupKey=`${newTest.grade}${newTest.group}`; const item:TestQ={q:newTest.q,options:[newTest.o1,newTest.o2,newTest.o3,newTest.o4],answer:newTest.correct,grade:newTest.grade,group:newTest.group,groupKey}; setLoading(true); try{ await api("records.create",{collection:"sakura_tests",value:item}); setTests(p=>[...p,item]); showMsg(`Тест ${groupKey} бүлэгт үүслээ! ✨`); setNewTest({q:'',o1:'',o2:'',o3:'',o4:'',correct:0,grade:'6',group:'а'}); }catch{ showMsg('Хадгалалт түр боломжгүй.'); } finally{ setLoading(false); } }
 async function addHomework(e:React.FormEvent){ e.preventDefault(); if(!newHw.title||!newHw.desc){ showMsg('Гарчиг, тайлбараа бичээрэй'); return; } const groupKey=`${newHw.grade}${newHw.group}`; const item:Homework={id:'hw'+Date.now(),title:newHw.title,subject:newHw.subject,grade:newHw.grade,group:newHw.group,groupKey,desc:newHw.desc,deadline:newHw.deadline,emoji:'📝'}; setLoading(true); try{ await api("records.create",{collection:"sakura_homeworks",value:item}); setHomeworks(p=>[item,...p]); showMsg(`Даалгавар ${groupKey} бүлэгт нэмэгдлээ! 📝`); setNewHw({title:'',subject:'Монгол хэл',grade:'6',group:'а',desc:'',deadline:'2026-12-08'}); }catch{ showMsg('Хадгалалт түр боломжгүй.'); } finally{ setLoading(false); } }
 async function submitHomework(hw:Homework){ const ans=hwAnswers[hw.id]; if(!ans?.trim()){ showMsg('Хариултаа эхлээд бичээрэй'); return; } const item={student:user?.name||'Сурагч',homework:hw.title,answer:ans,score:null,comment:'',date:'2026-12-03'}; setLoading(true); try{ const created:any=await api("records.create",{collection:"sakura_submissions",value:item}); setSubs(p=>[{id:created?.id||('sub'+Date.now()),...item},...p]); showMsg('Даалгавар илгээгдлээ! Багш шалгах болно 🌸'); setStars(s=>s+8); }catch{ showMsg('Илгээлт хадгалагдсангүй. Дахин оролдоно уу.'); } finally{ setLoading(false); } }
 async function gradeSubmission(s:Submission){ const g=gradeInputs[s.id]; const val=Number(g?.score); if(Number.isNaN(val)||val<0||val>100){ showMsg('0–100 хооронд оноо оруулна уу'); return; } const updated={...s,score:val,comment:g?.comment||s.comment}; setLoading(true); try{ await api("records.replace",{collection:"sakura_submissions",id:s.id,value:{student:s.student,homework:s.homework,answer:s.answer,score:val,comment:updated.comment,date:s.date}}); }catch{} setSubs(p=>p.map(x=>x.id===s.id?updated:x)); showMsg('Үнэлгээ хадгалагдлаа! ⭐'); setLoading(false); }
 async function sendClassChat(e:React.FormEvent){ e.preventDefault(); if(!classChatText.trim()) return; const groupKey = user?.role==='teacher' ? teacherChatGroup : (user?.groupKey||'');
   const grade = user?.role==='teacher' ? teacherChatGroup.replace(/[^0-9]/g,'') : (user?.grade||'');
   const group = user?.role==='teacher' ? teacherChatGroup.replace(/[0-9]/g,'') : (user?.group||'');
   const msg={from:user?.name||'Сурагч',text:classChatText.trim(),time:'Одоо',grade,group,groupKey}; setLoading(true); try{ await api("records.create",{collection:"sakura_class_chat",value:msg}); }catch{} setClassChat(p=>[...p,msg]); setClassChatText(''); setLoading(false); }

 // Private chat: only the sender + teacher see a thread
 async function sendPrivateChat(e:React.FormEvent){
   e.preventDefault();
   if(!privateText.trim()) return;
   if(user?.role==='teacher' && !privateThread){ showMsg('Эхлээд хариу бичих хүнээ сонгоно уу'); return; }
   const threadId = user?.role==='teacher' ? privateThread : (user?.username||'');
   const msg:PrivateMsg={from:user?.name||'Хэрэглэгч',fromUsername:user?.username||'',fromRole:user?.role||'',threadId,text:privateText.trim(),time:'Одоо'};
   setLoading(true);
   try{ await api("records.create",{collection:"sakura_private_chat",value:msg}); }catch{}
   setPrivateChat(p=>[...p,msg]);
   setPrivateText('');
   setLoading(false);
 }

 async function addNotice(e:React.FormEvent){
   e.preventDefault();
   if(!newNotice.title.trim()||!newNotice.text.trim()){ showMsg('Мэдэгдлийн гарчиг, агуулгаа бичээрэй'); return; }
   const item={title:newNotice.title.trim(),text:newNotice.text.trim(),time:'Одоо',author:user?.name||'Багш'};
   setLoading(true);
   try{
     const created:any=await api("records.create",{collection:"sakura_notices",value:item});
     setNotices(p=>[{id:created?.id,...item},...p]);
     showMsg('Мэдэгдэл нийтлэгдлээ! 📣');
     setNewNotice({title:'',text:''});
   }catch{ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); }
   finally{ setLoading(false); }
 }
 async function addStudent(e:React.FormEvent){
   e.preventDefault();
   if(!newStudent.name.trim()){ showMsg('Сурагчийн нэрийг бичээрэй'); return; }
   const groupKey=`${newStudent.grade}${newStudent.group}`;
   const alreadyRegistered = registeredStudentRecs.some(s=>s.name.trim().toLowerCase()===newStudent.name.trim().toLowerCase() && s.groupKey===groupKey);
   if(alreadyRegistered){ showMsg('Энэ хүүхэд аль хэдийн Сурагчаар бүртгүүлсэн байна. Ирцэд автоматаар гарна.'); return; }
   if(students.some(s=>s.name.trim().toLowerCase()===newStudent.name.trim().toLowerCase() && s.groupKey===groupKey)){ showMsg('Энэ хүүхэд аль хэдийн нэмэгдсэн байна.'); return; }
   const item:StudentRec={id:'stu'+Date.now(),name:newStudent.name.trim(),grade:newStudent.grade,group:newStudent.group,groupKey};
   setLoading(true);
   try{
     const created:any=await api("records.create",{collection:"sakura_students",value:item});
     setStudents(p=>[{...item,id:created?.id||item.id},...p]);
     showMsg(`Сурагч ${groupKey} бүлэгт нэмэгдлээ! 🌸`);
     setNewStudent({name:'',grade:newStudent.grade,group:newStudent.group});
   }catch{ showMsg('Хадгалалт түр боломжгүй. Дахин оролдоно уу.'); }
   finally{ setLoading(false); }
 }
 async function confirmDeleteStudent(){
   const st=pendingDelete; if(!st) return;
   setLoading(true);
   try{
     const attToDelete=attendance.filter(a=>a.studentId===st.id || (a.studentName===st.name && a.groupKey===st.groupKey));
     const gradesToDelete=grades.filter(g=>g.studentId===st.id || (g.studentName===st.name && g.groupKey===st.groupKey));
     const subsToDelete=subs.filter(s=>s.student===st.name);
     if(st.userId){ try{ await api("records.delete",{collection:"sakura_users",id:st.userId}); }catch{} }
     const manual=students.find(x=>x.id===st.id);
     if(manual){ try{ await api("records.delete",{collection:"sakura_students",id:manual.id}); }catch{} }
     for(const a of attToDelete){ try{ await api("records.delete",{collection:"sakura_attendance",id:a.id}); }catch{} }
     for(const g of gradesToDelete){ try{ await api("records.delete",{collection:"sakura_grades",id:g.id}); }catch{} }
     for(const s of subsToDelete){ try{ await api("records.delete",{collection:"sakura_submissions",id:s.id}); }catch{} }
     setRegisteredUsers(p=>p.filter((u:any)=>String(u.id)!==String(st.userId)));
     setStudents(p=>p.filter(x=>x.id!==st.id));
     setAttendance(p=>p.filter(a=>!(a.studentId===st.id || (a.studentName===st.name && a.groupKey===st.groupKey))));
     setGrades(p=>p.filter(g=>!(g.studentId===st.id || (g.studentName===st.name && g.groupKey===st.groupKey))));
     setSubs(p=>p.filter(s=>s.student!==st.name));
     setPendingDelete(null);
     showMsg(`${st.name} сурагчийн нэвтрэх эрх, ирц, дүн бүгд устгагдлаа`);
   }finally{ setLoading(false); }
 }

 async function saveAttendance(){
   const rows = attendanceGroupStudents.filter(st=>attendanceDraft[st.id]);
   if(rows.length===0){ showMsg('Эхлээд дор хаяж нэг сурагчийн ирцийг сонгоно уу'); return; }
   setLoading(true);
   setAttendanceResult('');
   let saved=0;
   let error:string|null=null;
   try{
     for(const st of rows){
       const status=attendanceDraft[st.id];
       const existing=attendance.find(a=>a.studentId===st.id && a.date===attendanceDate && a.subject===attendanceSubject);
       const value={id:existing?.id||('att'+Date.now()+'_'+st.id),studentId:st.id,studentName:st.name,grade:st.grade,group:st.group,groupKey:st.groupKey,date:attendanceDate,subject:attendanceSubject,status};
       if(existing){
         await api("records.replace",{collection:"sakura_attendance",id:existing.id,value});
       }else{
         await api("records.create",{collection:"sakura_attendance",value});
       }
       saved+=1;
     }
   }catch(e){ error=e instanceof Error?e.message:String(e); }
   let reloadError:string|null=null;
   try{
     const data:any=await api("records.list",{collection:"sakura_attendance"}).catch(()=>({records:[]}));
     if(data.records?.length) setAttendance(data.records.map((r:any)=>({id:r.id,...r.value})));
   }catch(e){ reloadError=e instanceof Error?e.message:String(e); }
   setAttendanceResult(`Хадгалагдсан: ${saved} • Үлдсэн: ${rows.length-saved}${error?` • Алдаа: ${error}`:''}${reloadError?` • Дахин ачаалахад алдаа: ${reloadError}`:''}`);
   if(!error) showMsg(`Ирц хадгалагдлаа! ✅ (${saved}/${rows.length})`);
   setLoading(false);
 }

 const roleButtons = ([['student','Сурагч','🧒'],['teacher','Багш','👩‍🏫'],['parent','Эцэг эх','👨‍👩‍👧']] as [Role,string,string][]);

 const loginView = (
   <main className="relative z-10 mx-auto max-w-6xl px-4 pb-10 pt-5 sm:px-6">
    <div className="flex items-center justify-between"><div className="flex items-center gap-2"><span className="text-4xl">🌸</span><div><p className="display text-2xl font-extrabold leading-none text-[#C9184A]">Jumie</p></div></div></div>
    <section className="mt-6 grid items-center gap-6 lg:grid-cols-[1.1fr_.9fr]">
     <div><h1 className="display text-[clamp(2.4rem,7vw,4.2rem)] font-extrabold leading-[.95] text-[#3A2030]">Jumie-д<br/><span className="text-[#FF5C8A]">тавтай морилно уу</span></h1><p className="mt-4 max-w-md text-base font-semibold leading-relaxed text-[#8A5A6E]">Тус сайт нь зөвхөн бүртгүүлсэн хүмүүст зориулагдсан. Эхлээд бүртгүүлж, дараа нь нэвтрэх нэр, нууц үгээрээ нэвтэрнэ.</p></div>
     <div className="rounded-[32px] bg-white p-5 shadow-[0_20px_50px_rgba(255,92,138,.22)] pop">
      <div className="grid grid-cols-2 gap-2 rounded-2xl bg-[#FFF7FA] p-1.5">
        <button type="button" onClick={()=>setAuthTab('login')} className={`rounded-xl py-3 font-extrabold ${authTab==='login'?'bg-[#FF5C8A] text-white shadow':'text-[#3A2030]'}`}>Нэвтрэх</button>
        <button type="button" onClick={()=>setAuthTab('register')} className={`rounded-xl py-3 font-extrabold ${authTab==='register'?'bg-[#FF5C8A] text-white shadow':'text-[#3A2030]'}`}>Бүртгүүлэх</button>
      </div>

      {authTab==='login' ? (
      <form onSubmit={handleLogin}>
      <h2 className="display mt-4 text-2xl font-extrabold">Нэвтрэх 👋</h2>
      <p className="mt-1 text-sm font-bold text-[#8A5A6E]">{loginRole==='parent' ? 'Хүүхдийнхээ анги, бүлэг, нэрийг сонгож, хүүхдийнхээ нууц үгээр нэвтэрнэ.' : 'Бүртгүүлсэн нэвтрэх нэр, нууц үгээрээ нэвтэрнэ.'}</p>
      <p className="mt-3 text-sm font-extrabold">Эрх сонгох</p>
      <div className="mt-2 grid grid-cols-3 gap-2">{roleButtons.map(([r,label,em])=>(<button type="button" key={r} onClick={()=>setLoginRole(r)} className={`btn-press rounded-2xl border-2 p-3 text-center ${loginRole===r?'border-[#FF5C8A] bg-[#FFD6E8] shadow':'border-[#FFD6E8] bg-[#FFF7FA]'}`}><span className="text-3xl">{em}</span><span className="mt-1 block text-sm font-extrabold">{label}</span></button>))}</div>
      {loginRole==='parent' ? (<>
        <div className="mt-4 grid grid-cols-2 gap-3">
          <div><label className="block text-sm font-extrabold">Хүүхдийн анги</label><select value={parentGrade} onChange={e=>{setParentGrade(e.target.value); setParentChildId('');}} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div>
          <div><label className="block text-sm font-extrabold">Хүүхдийн бүлэг</label><select value={parentGroup} onChange={e=>{setParentGroup(e.target.value); setParentChildId('');}} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select></div>
        </div>
        <label className="mt-3 block text-sm font-extrabold">Хүүхдээ сонгох</label>
        {parentChildOptions.length===0 ? (
          <p className="mt-1 rounded-2xl bg-[#FFF7FA] p-3 text-sm font-bold text-[#8A5A6E]">Эхлээд хүүхдээ Сурагчаар бүртгүүлнэ үү</p>
        ) : (
          <select value={parentChildId} onChange={e=>setParentChildId(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold"><option value="">— Хүүхдээ сонгоно уу —</option>{parentChildOptions.map((c:any)=>(<option key={c.id} value={c.id}>{c.name} • {c.grade}{c.group} бүлэг</option>))}</select>
        )}
        <label className="mt-3 block text-sm font-extrabold">Хүүхдийн нууц үг</label><input type="password" value={parentChildPassword} onChange={e=>setParentChildPassword(e.target.value)} placeholder="Хүүхдийн нууц үг" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      </>) : (<>
        <label className="mt-4 block text-sm font-extrabold">Нэвтрэх нэр</label><input value={loginUsername} onChange={e=>setLoginUsername(e.target.value)} placeholder="Бүртгүүлсэн нэвтрэх нэр" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
        <label className="mt-3 block text-sm font-extrabold">Нууц үг</label><input type="password" value={loginPassword} onChange={e=>setLoginPassword(e.target.value)} placeholder="Нууц үг" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      </>)}
      <button disabled={authLoading || (loginRole==='parent' && parentChildOptions.length===0)} className="btn-press mt-5 w-full rounded-2xl bg-[#FF5C8A] py-4 text-lg font-extrabold text-white shadow-lg shadow-pink-300 disabled:opacity-60">🌸 Нэвтрэх</button>
      <p className="mt-3 text-center text-xs font-bold leading-relaxed text-[#8A5A6E]">{loginRole==='parent' ? 'Эцэг эх нь хүүхдийнхээ нууц үгээр нэвтэрч, хүүхдийнхээ ирц, дүнг харна.' : 'Бүртгүүлээгүй нэрээр нэвтрэх боломжгүй. Эхлээд “Бүртгүүлэх” табаар бүртгүүлээрэй.'}</p>
      </form>
      ) : (
      <form onSubmit={handleRegister}>
      <h2 className="display mt-4 text-2xl font-extrabold">Бүртгүүлэх ✨</h2>
      <p className="mt-3 text-sm font-extrabold">Эрх сонгох</p>
      <div className="mt-2 grid grid-cols-3 gap-2">{roleButtons.map(([r,label,em])=>(<button type="button" key={r} onClick={()=>setRegRole(r)} className={`btn-press rounded-2xl border-2 p-3 text-center ${regRole===r?'border-[#FF5C8A] bg-[#FFD6E8] shadow':'border-[#FFD6E8] bg-[#FFF7FA]'}`}><span className="text-3xl">{em}</span><span className="mt-1 block text-sm font-extrabold">{label}</span></button>))}</div>
      {regRole==='teacher' && <p className="mt-3 rounded-2xl bg-[#FFF7FA] p-3 text-sm font-bold text-[#8A5A6E]">Тус сайтад ганцхан багш нэвтрэх эрхтэй. Багш анги, бүлэг сонгох шаардлагагүй.</p>}
      <label className="mt-4 block text-sm font-extrabold">Бүтэн нэр</label><input value={regName} onChange={e=>setRegName(e.target.value)} placeholder="Жишээ: Болд Ану" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      <label className="mt-3 block text-sm font-extrabold">Нэвтрэх нэр үүсгэх</label><input value={regUsername} onChange={e=>setRegUsername(e.target.value)} placeholder="Жишээ: anu_6a" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      <label className="mt-3 block text-sm font-extrabold">Нууц үг үүсгэх</label><input type="password" value={regPassword} onChange={e=>setRegPassword(e.target.value)} placeholder="Хамгийн багадаа 4 тэмдэгт" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      <label className="mt-3 block text-sm font-extrabold">Нууц үг давтах</label><input type="password" value={regConfirm} onChange={e=>setRegConfirm(e.target.value)} placeholder="Нууц үгээ дахин бичнэ үү" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      {regRole!=='teacher' && <>
        <div className="mt-3 grid grid-cols-2 gap-3">
          <div><label className="block text-sm font-extrabold">Хэддүгээр анги</label><select value={regGrade} onChange={e=>setRegGrade(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div>
          <div><label className="block text-sm font-extrabold">Ямар бүлэг</label><select value={regGroup} onChange={e=>setRegGroup(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select></div>
        </div>
        <p className="mt-2 text-xs font-bold text-[#8A5A6E]">Таны бүлэг: <b className="text-[#C9184A]">{regGrade}{regGroup}</b> — чат, хичээл энэ бүлгээрээ нээгдэнэ.</p>
      </>}
      {regRole==='parent' && <>
        <label className="mt-3 block text-sm font-extrabold">Хүүхдийн нэр</label><input value={regChild} onChange={e=>setRegChild(e.target.value)} placeholder="Хүүхдийн бүтэн нэр" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/>
      </>}
      <button disabled={authLoading} className="btn-press mt-5 w-full rounded-2xl bg-[#FF5C8A] py-4 text-lg font-extrabold text-white shadow-lg shadow-pink-300 disabled:opacity-60">✨ Бүртгүүлэх</button>
      </form>
      )}
     </div>
    </section>
   </main>
 );

 const nav = user ? (user.role==='student'
  ? [['today','Өнөөдөр',Home],['lessons','Хичээл',BookOpen],['textbooks','Сурах бичиг',Book],['test','Тест',PenLine],['homework','Даалгавар',ClipboardCheck],['class-chat','Ангийн чат',MessageCircle],['private-chat','Багш руу чат бичих',MessageCircle],['attendance','Ирц',CalendarCheck],['grades','Миний дүн',Trophy],['teacher-info','Багшийн мэдээлэл',User],['notices','Мэдэгдэл',Bell]]
  : user.role==='parent'
  ? [['child','Нүүр',Heart],['grades','Хүүхдийн дүн',Sparkles],['child-attendance','Хүүхдийн ирц',CalendarCheck],['teacher-info','Багшийн мэдээлэл',User],['notices','Мэдэгдэл',Bell],['private-chat','Багш руу чат бичих',MessageCircle]]
  : [['dashboard','Хянах самбар',Home],['add-lesson','Хичээл нэмэх',Plus],['add-textbook','Сурах бичиг оруулах',Book],['add-test','Тест нэмэх',PenLine],['add-hw','Даалгавар',ClipboardCheck],['grading','Шалгах',Award],['grade-entry','Дүн оруулах',Sparkles],['students','Сурагч нэмэх',UserPlus],['attendance','Ирц',CalendarCheck],['teacher-info','Багшийн мэдээлэл',User],['add-notice','Мэдэгдэл оруулах',Bell],['notices','Мэдэгдэл',Bell],['class-chat','Ангийн чат',MessageCircle],['private-chat','Хувийн чат',MessageCircle]]) : [];

 const renderTextbooks=(list:Textbook[],title:string,canDelete=false)=>(
   <section className="mt-4"><h2 className="display text-3xl font-extrabold">{title}</h2>
   {list.length===0 ? <div className="mt-4 rounded-[28px] bg-white p-6 text-center shadow"><p className="text-4xl">📚</p><p className="mt-2 font-extrabold">Одоогоор сурах бичиг оруулагдаагүй байна</p><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">Багш сурах бичиг оруулахад энд гарна.</p></div> :
   <div className="mt-4 grid gap-4 sm:grid-cols-2">{list.map(tb=>(<article key={tb.id} className="rounded-[28px] border border-[#FFD6E8] bg-white p-4 shadow card-hover"><div className="flex items-start justify-between gap-2"><span className="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-[#FFD6E8] text-2xl">📚</span><Pill>{tb.subject}</Pill></div><h3 className="display mt-3 text-xl font-extrabold leading-tight [overflow-wrap:anywhere]">{tb.title}</h3><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">{tb.groupKey} бүлэг • {tb.grade}-р анги</p><p className="mt-2 text-sm font-semibold leading-relaxed [overflow-wrap:anywhere]">{tb.desc}</p>{tb.link ? <a href={tb.link} target="_blank" rel="noopener noreferrer" className="btn-press mt-3 inline-flex items-center gap-1 rounded-2xl bg-[#FF5C8A] px-4 py-2.5 text-sm font-extrabold text-white"><ExternalLink size={16}/> Сурах бичиг нээх</a> : <p className="mt-3 text-sm font-bold text-[#8A5A6E]">Холбоос оруулаагүй байна.</p>}{canDelete && <button onClick={()=>setPendingTextbookDelete(tb)} className="btn-press ml-2 mt-3 inline-flex items-center gap-1 rounded-2xl border-2 border-red-200 bg-red-50 px-4 py-2.5 text-sm font-extrabold text-red-600"><Trash2 size={15}/> Устгах</button>}</article>))}</div>}
   </section>
 );
 const renderTeacherInfo=()=>{
   const initial=(teacherProfile?.fullName||'Б').trim().charAt(0).toUpperCase()||'Б';
   if(user?.role==='teacher'){
     return (<section className="mt-4"><h2 className="display text-3xl font-extrabold">Багшийн мэдээлэл 👩‍🏫</h2><div className="mt-4 rounded-[28px] bg-white p-5 shadow"><div className="flex items-center gap-4"><div className="flex h-20 w-20 shrink-0 items-center justify-center rounded-full bg-[#FFD6E8] text-3xl font-extrabold text-[#C9184A]">{initial}</div><div><p className="font-extrabold">Зураг</p><p className="text-sm font-semibold text-[#8A5A6E]">Зураг оруулах боломж одоогоор байхгүй байна — нэрний эхний үсгээр хийсэн дугуй аватар харагдана.</p></div></div><form onSubmit={saveTeacherProfile} className="mt-5"><label className="block text-sm font-extrabold">Овог нэр</label><input value={teacherForm.fullName} onChange={e=>setTeacherForm({...teacherForm,fullName:e.target.value})} placeholder="Жишээ: Болд Ану" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><label className="mt-3 block text-sm font-extrabold">Утасны дугаар</label><input value={teacherForm.phone} onChange={e=>setTeacherForm({...teacherForm,phone:e.target.value})} placeholder="Жишээ: 99112233" inputMode="tel" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><label className="mt-3 block text-sm font-extrabold">Gmail хаяг</label><input type="email" value={teacherForm.gmail} onChange={e=>setTeacherForm({...teacherForm,gmail:e.target.value})} placeholder="Жишээ: bagsh@gmail.com" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">💾 Хадгалах</button>{teacherResult&&<p className="mt-2 text-center text-sm font-bold text-green-700">{teacherResult}</p>}</form></div></section>);
   }
   if(!teacherProfile || !teacherProfile.fullName){
     return (<section className="mt-4"><h2 className="display text-3xl font-extrabold">Багшийн мэдээлэл 👩‍🏫</h2><div className="mt-4 rounded-[28px] bg-white p-6 text-center shadow"><p className="text-4xl">👩‍🏫</p><p className="mt-2 font-extrabold">Багш одоогоор мэдээллээ оруулаагүй байна</p></div></section>);
   }
   return (<section className="mt-4"><h2 className="display text-3xl font-extrabold">Багшийн мэдээлэл 👩‍🏫</h2><div className="mt-4 rounded-[28px] bg-white p-5 shadow"><div className="flex flex-wrap items-center gap-4"><div className="flex h-20 w-20 shrink-0 items-center justify-center rounded-full bg-[#FFD6E8] text-3xl font-extrabold text-[#C9184A]">{initial}</div><div className="min-w-0"><h3 className="display text-2xl font-extrabold [overflow-wrap:anywhere]">{teacherProfile.fullName}</h3><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Багш</p></div></div><div className="mt-5 space-y-3"><div className="flex items-center gap-3 rounded-2xl bg-[#FFF7FA] p-3"><span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-[#FFD6E8]"><Phone size={18}/></span><div className="min-w-0"><p className="text-xs font-bold text-[#8A5A6E]">Утасны дугаар</p><p className="font-extrabold [overflow-wrap:anywhere]">{teacherProfile.phone||'—'}</p></div></div><div className="flex items-center gap-3 rounded-2xl bg-[#FFF7FA] p-3"><span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-[#FFD6E8]"><Mail size={18}/></span><div className="min-w-0"><p className="text-xs font-bold text-[#8A5A6E]">Gmail хаяг</p><p className="font-extrabold [overflow-wrap:anywhere]">{teacherProfile.gmail||'—'}</p></div></div></div><p className="mt-4 text-sm font-bold text-[#8A5A6E]">Энэ мэдээллийг зөвхөн багш засна.</p></div></section>);
 };
 const renderAttendanceTable=(list:AttendanceRec[])=>(
   <div className="mt-3 overflow-x-auto">
     <table className="w-full min-w-[520px] text-left text-sm">
       <thead><tr className="border-b-2 border-[#FFD6E8] text-xs font-extrabold text-[#8A5A6E]"><th className="px-2 py-2">Огноо</th><th className="px-2 py-2">Хичээл</th><th className="px-2 py-2">Сурагч</th><th className="px-2 py-2">Бүлэг</th><th className="px-2 py-2">Төлөв</th></tr></thead>
       <tbody>{list.map(a=>(<tr key={a.id} className="border-b border-[#FFD6E8]/60"><td className="px-2 py-2 font-bold">{a.date}</td><td className="px-2 py-2 font-semibold">{a.subject}</td><td className="px-2 py-2 font-bold [overflow-wrap:anywhere]">{a.studentName}</td><td className="px-2 py-2 font-semibold">{a.groupKey}</td><td className="px-2 py-2 font-extrabold">{STATUS_LABEL[a.status]}</td></tr>))}</tbody>
     </table>
     {list.length===0 && <p className="py-5 text-center text-sm font-bold text-[#8A5A6E]">Одоохондоо ирцийн бичлэг алга.</p>}
   </div>
 );
 const renderNotices=()=>(
   <section className="mt-4"><h2 className="display text-3xl font-extrabold">Сургуулийн мэдэгдэл 📣</h2>
   {notices.length===0 ? <div className="mt-4 rounded-[28px] bg-white p-6 text-center shadow"><p className="text-3xl">📣</p><p className="mt-2 font-extrabold">Одоогоор мэдэгдэл алга</p><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">Багш мэдэгдэл оруулахад энд гарна.</p></div> :
   <div className="mt-4 space-y-3">{notices.map((n,i)=>(<article key={n.id||i} className="rounded-[24px] bg-white p-4 shadow"><div className="flex justify-between gap-2"><h3 className="font-extrabold [overflow-wrap:anywhere]">{n.title}</h3><span className="shrink-0 text-xs font-bold text-[#8A5A6E]">{n.time}</span></div><p className="mt-1 text-sm font-semibold leading-relaxed [overflow-wrap:anywhere]">{n.text}</p>{n.author&&<p className="mt-1 text-xs font-bold text-[#8A5A6E]">— {n.author}</p>}</article>))}</div>}
   </section>
 );
 const renderAttendanceSummary=(list:AttendanceRec[],title:string)=>{ const t=attendanceTotals(list); return (
   <section className="mt-4">
     <h2 className="display text-3xl font-extrabold">{title}</h2>
     <div className="mt-4 grid gap-3 sm:grid-cols-4">
       <Card><p className="text-3xl">✅</p><p className="display mt-1 text-2xl font-extrabold">{t.present}</p><p className="text-xs font-bold text-[#8A5A6E]">Ирсэн</p></Card>
       <Card><p className="text-3xl">❌</p><p className="display mt-1 text-2xl font-extrabold">{t.absent}</p><p className="text-xs font-bold text-[#8A5A6E]">Тасалсан</p></Card>
       <Card><p className="text-3xl">🤒</p><p className="display mt-1 text-2xl font-extrabold">{t.sick}</p><p className="text-xs font-bold text-[#8A5A6E]">Өвчтэй</p></Card>
       <Card><p className="text-3xl">📝</p><p className="display mt-1 text-2xl font-extrabold">{t.excused}</p><p className="text-xs font-bold text-[#8A5A6E]">Чөлөөтэй</p></Card>
     </div>
     <div className="mt-4 rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap justify-between gap-2"><h3 className="font-extrabold">Ирцийн түүх — нийт {t.total} бичлэг</h3><Pill>Зөвхөн өөрийн / хүүхдийн ирц харагдана</Pill></div>{renderAttendanceTable([...list].sort((a,b)=>b.date.localeCompare(a.date)))}</div>
   </section>
 ); };

 const renderGrades=(list:GradeRec[],title:string)=>{
   if(list.length===0) return (<section className="mt-4"><h2 className="display text-3xl font-extrabold">{title}</h2><div className="mt-4 rounded-[28px] bg-white p-6 text-center shadow"><p className="text-3xl">📊</p><p className="mt-2 font-extrabold">Багш одоогоор дүн оруулаагүй байна</p><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">Багш дүн оруулахад энд харагдана.</p></div></section>);
   const sorted=[...list].sort((a,b)=>b.date.localeCompare(a.date));
   const avg=list.reduce((s,g)=>s+g.score,0)/list.length;
   const bySubject:Record<string,GradeRec[]>={};
   list.forEach(g=>{ (bySubject[g.subject]=bySubject[g.subject]||[]).push(g); });
   return (<section className="mt-4"><h2 className="display text-3xl font-extrabold">{title}</h2><div className="mt-4 grid gap-3 sm:grid-cols-3"><Card><p className="text-3xl">📊</p><p className="display mt-1 text-2xl font-extrabold">{avg.toFixed(1)}</p><p className="text-xs font-bold text-[#8A5A6E]">Дундаж дүн • {list.length} дүн</p></Card>{Object.entries(bySubject).map(([subj,arr])=>{ const sArr=[...arr].sort((a,b)=>a.date.localeCompare(b.date)); const sAvg=arr.reduce((x,g)=>x+g.score,0)/arr.length; const last=sArr[sArr.length-1]; const prev=sArr.length>1?sArr[sArr.length-2]:null; const diff=prev?last.score-prev.score:null; return <Card key={subj}><p className="text-sm font-bold text-[#8A5A6E]">{subj}</p><p className="display mt-1 text-2xl font-extrabold">{sAvg.toFixed(1)}</p><p className="text-xs font-bold">{diff===null?'Сүүлийн дүн: '+last.score:(diff>=0?`Сүүлийн ахиц: +${diff} оноо`:`Сүүлийн ахиц: ${diff} оноо`)}</p></Card>; })}</div><div className="mt-4 space-y-3">{sorted.map(g=>(<article key={g.id} className="rounded-[24px] bg-white p-4 shadow"><div className="flex flex-wrap items-center justify-between gap-2"><div><h3 className="font-extrabold [overflow-wrap:anywhere]">{g.subject} — {g.studentName}</h3><p className="text-xs font-bold text-[#8A5A6E]">{g.date} • {g.groupKey} бүлэг{g.teacher?` • ${g.teacher}`:''}</p></div><span className="rounded-full bg-[#FFD6E8] px-4 py-1 text-lg font-extrabold text-[#C9184A]">{g.score}</span></div>{g.comment&&<p className="mt-2 rounded-xl bg-[#FFF7FA] p-3 text-sm font-semibold leading-relaxed [overflow-wrap:anywhere]">Багшийн үнэлгээ: {g.comment}</p>}</article>))}</div></section>);
 };
 return <div data-safe-area-inset-root style={{boxSizing:'border-box',paddingTop:'var(--safe-area-inset-top)'}} className="min-h-[100dvh] bg-[var(--cream)] relative overflow-x-clip">
  <Petals/>
  {!user ? loginView : (<>
  <div className="relative z-10 mx-auto flex min-h-[calc(100dvh-var(--safe-area-inset-top))] max-w-[1280px] flex-col px-3 pb-4 pt-3 sm:px-5 lg:flex-row lg:gap-5">
   <aside className="mb-3 rounded-[28px] bg-white p-3 shadow lg:mb-0 lg:w-[260px] lg:shrink-0">
    <div className="flex items-center gap-3"><div className="flex h-12 w-12 items-center justify-center rounded-2xl bg-[#FFD6E8] text-2xl">{user.role==='teacher'?'👩‍🏫':user.role==='parent'?'👨‍👩‍👧':'🧒'}</div><div className="min-w-0"><p className="truncate font-extrabold [overflow-wrap:anywhere]">{user.name}</p><p className="text-xs font-bold text-[#FF5C8A]">{user.role==='teacher'?'Багш':user.role==='parent'?'Эцэг эх':'Сурагч'}{user.role!=='teacher' ? ` • ${user.groupKey} бүлэг` : ''}</p><p className="text-xs font-bold text-[#8A5A6E]">@{user.username}</p></div></div>
    <nav className="scroll-thin mt-4 flex gap-2 overflow-x-auto pb-1 lg:flex-col lg:overflow-visible">{nav.map(([k,label,Icon]:any)=>(<button key={k} onClick={()=>setView(k)} className={`btn-press flex shrink-0 items-center gap-2 whitespace-nowrap rounded-2xl px-3 py-3 text-sm font-extrabold ${view===k?'bg-[#FF5C8A] text-white shadow':'bg-[#FFF7FA] text-[#3A2030]'}`}><Icon size={18}/>{label}</button>))}</nav>
    <button onClick={logout} className="btn-press mt-4 flex w-full items-center justify-center gap-2 rounded-2xl border-2 border-[#FFD6E8] py-3 font-extrabold text-[#C9184A]"><LogOut size={17}/> Гарах</button>
   </aside>

   <main className="min-w-0 flex-1">
    <header className="flex flex-wrap items-center justify-between gap-2 rounded-[24px] bg-white px-4 py-3 shadow"><div><h1 className="display text-xl font-extrabold leading-none">🌸 Jumie</h1><p className="text-xs font-bold text-[#8A5A6E]">Сайн байна уу, {user.name}! {user.role!=='teacher' ? `Таны бүлэг: ${user.groupKey}` : 'Багшийн хуудас'}</p></div><div className="flex items-center gap-2"><span className="rounded-full bg-[#FFF3A6] px-3 py-1 text-sm font-extrabold">⭐ {stars} од</span>{user.role!=='teacher' && <span className="rounded-full bg-[#FFD6E8] px-3 py-1 text-sm font-extrabold">🌸 {user.groupKey} бүлэг</span>}</div></header>

    {/* STUDENT */}
    {user.role==='student'&&<>
     {(view==='today'||view==='lessons')&&<section className="mt-4"><div className="flex items-end justify-between"><div><p className="text-xs font-extrabold tracking-widest text-[#FF5C8A]">ӨНӨӨДРИЙН ХИЧЭЭЛ • {user.groupKey} БҮЛЭГ</p><h2 className="display text-3xl font-extrabold">Өнөөдөр юу сурах вэ? 📚</h2></div><span className="bounce-soft text-4xl">🌸</span></div>
     {filteredLessons.length===0 ? (
       <div className="mt-4 rounded-[28px] border border-dashed border-[#FF8FAB] bg-white p-6 text-center shadow"><p className="text-4xl">📚</p><p className="mt-2 text-lg font-extrabold">Одоогоор хичээл оруулагдаагүй байна, багш оруулахыг хүлээнэ үү</p><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">{user.groupKey} бүлэгт зориулсан хичээл энд гарна.</p></div>
     ) : (
       <div className="mt-4 grid gap-4 sm:grid-cols-2 xl:grid-cols-3">{filteredLessons.map(l=>(<article key={l.id} className="rounded-[28px] border border-[#FFD6E8] bg-white p-4 shadow card-hover"><div className="flex items-start justify-between"><span className="text-4xl">{l.emoji}</span><Pill>{l.subject}</Pill></div><h3 className="display mt-3 text-xl font-extrabold leading-tight [overflow-wrap:anywhere]">{l.title}</h3><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">{l.groupKey} бүлэг • {l.minutes} минут • {l.author}</p><p className="mt-2 line-clamp-2 text-sm font-semibold leading-relaxed">{l.content}</p><button onClick={()=>setSelectedLesson(l)} className="btn-press mt-4 flex w-full items-center justify-center gap-1 rounded-2xl bg-[#FF5C8A] py-3 font-extrabold text-white">Хичээл үзэх <ChevronRight size={17}/></button></article>))}</div>
     )}
     {view==='today'&&<button onClick={()=>setView('class-chat')} className="btn-press mt-4 flex w-full items-center gap-4 rounded-[28px] bg-white p-4 text-left shadow"><span className="flex h-14 w-14 shrink-0 items-center justify-center rounded-2xl bg-[#FFD6E8] text-3xl">💬</span><span className="min-w-0 flex-1"><span className="display block text-xl font-extrabold">Ангийн чат — {user.groupKey} 💬</span><span className="block text-sm font-semibold text-[#8A5A6E]">Зөвхөн {user.groupKey} бүлгийнхэн харна • {chatFiltered.length} мессеж байна</span></span><span className="font-extrabold text-[#FF5C8A]">→</span></button>}
     {view==='lessons'&&<div className="mt-6 rounded-[28px] bg-[#3A2030] p-5 text-white"><h3 className="display text-xl font-extrabold">✍️ Монгол бичиг — босоо бичгийн жишээ</h3><div className="mt-4 flex gap-6 overflow-x-auto"><div className="vertical-mongol h-44 rounded-2xl bg-white p-4 text-2xl font-bold text-[#3A2030]">ᠮᠣᠩᠭᠣᠯ ᠪᠢᠴᠢᠭ ᠪᠣᠯ ᠮᠢᠨᠦ ᠪᠠᠬᠠᠷᠬᠠᠯ</div><div className="min-w-[220px]"><p className="font-extrabold">Тайлбар:</p><p className="mt-1 text-sm leading-relaxed text-white/85">Монгол бичиг дээрээс доош бичигдэнэ. Энэ жишээнд “Монгол бичиг бол миний бахархал” гэж бичсэн байна.</p><p className="mt-3 rounded-xl bg-white/10 p-3 text-sm font-bold">Миний нэр • Миний анги • Миний дуртай хичээл</p></div></div></div>}
     </section>}
     {view==='test'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-5 shadow"><div className="flex flex-wrap justify-between gap-2"><div><h2 className="display text-2xl font-extrabold">🎮 Тест — {user.groupKey} бүлэг</h2><p className="text-sm font-semibold text-[#8A5A6E]">{testsFiltered.length} асуулт • Зөв хариулт бүр од авчирна</p></div><span className="rounded-full bg-[#FFF3A6] px-3 py-1 font-extrabold">⭐ {checked?`${score}/${testsFiltered.length} оноо`: 'Эхлээгүй'}</span></div>
     {testsFiltered.length===0 ? <div className="mt-5 rounded-2xl bg-[#FFF7FA] p-6 text-center"><p className="text-3xl">🎮</p><p className="mt-2 font-extrabold">Одоогоор тест оруулагдаагүй байна, багш оруулахыг хүлээнэ үү</p></div> : <>
     <div className="mt-5 space-y-5">{testsFiltered.map((t,qi)=>(<div key={qi} className="rounded-2xl border border-[#FFD6E8] bg-[#FFF7FA] p-4"><p className="font-extrabold"><span className="mr-2 rounded-full bg-[#FF5C8A] px-2 py-0.5 text-white">{qi+1}</span>{t.q}</p><div className="mt-3 grid gap-2 sm:grid-cols-2">{t.options.map((o,oi)=>{ const sel=answers[qi]===oi; const show=checked; const isCorrect=t.answer===oi; const cls=show&&isCorrect?'border-green-500 bg-green-100 text-green-800':show&&sel?'border-red-400 bg-red-50 text-red-700':sel?'border-[#FF5C8A] bg-[#FFD6E8]':'border-[#FFD6E8] bg-white'; return <button key={oi} onClick={()=>!checked&&setAnswers(p=>({...p,[qi]:oi}))} className={`btn-press rounded-xl border-2 px-3 py-3 text-left text-sm font-bold ${cls}`}>{['А','Б','В','Г'][oi]}. {o} {show&&isCorrect?' ✅':show&&sel?' ❌':''}</button> })}</div></div>))}</div>{!checked?<button onClick={()=>{ if(Object.keys(answers).length<testsFiltered.length){ showMsg('Бүх асуултад хариулаарай'); return; } setChecked(true); setStars(s=>s+score*2); }} className="btn-press mt-5 w-full rounded-2xl bg-[#FF5C8A] py-4 text-lg font-extrabold text-white">✅ Шалгах</button>:<div className="mt-5 rounded-2xl bg-[#FFD6E8] p-4 text-center"><p className="display text-2xl font-extrabold">Таны оноо: {score} / {testsFiltered.length} 🎉</p><p className="mt-1 font-bold">{score>=5?'Гайхалтай! 🌸':score>=3?'Сайн байна! Бага зэрэг давтаарай.':'Бүү шантраарай, дахин оролдоорой 💪'}</p><button onClick={()=>{setChecked(false);setAnswers({});}} className="btn-press mt-3 rounded-full bg-white px-5 py-2 font-extrabold text-[#C9184A]">Дахин оролдох</button></div>}</>}
     </div></section>}
     {view==='homework'&&<section className="mt-4"><h2 className="display text-3xl font-extrabold">Гэрийн даалгавар 📝 — {user.groupKey}</h2>
     {filteredHw.length===0 ? <div className="mt-4 rounded-[28px] bg-white p-6 text-center shadow"><p className="text-3xl">📝</p><p className="mt-2 font-extrabold">Одоогоор даалгавар оруулагдаагүй байна, багш оруулахыг хүлээнэ үү</p></div> :
     <div className="mt-4 grid gap-4">{filteredHw.map(h=>(<article key={h.id} className="rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap justify-between gap-2"><div className="flex items-center gap-3"><span className="text-3xl">{h.emoji}</span><div><h3 className="font-extrabold [overflow-wrap:anywhere]">{h.title}</h3><p className="text-xs font-bold text-[#8A5A6E]">{h.subject} • {h.groupKey} бүлэг • Дуусах: {h.deadline}</p></div></div><button onClick={()=>setDoneHw(p=>{const n=new Set(p); n.has(h.id)?n.delete(h.id):n.add(h.id); return n;})} className={`btn-press rounded-full px-4 py-2 text-sm font-extrabold ${doneHw.has(h.id)?'bg-green-100 text-green-700':'bg-[#FFD6E8] text-[#C9184A]'}`}>{doneHw.has(h.id)?'✓ Хийсэн':'Хийсэн гэж тэмдэглэх'}</button></div><p className="mt-2 text-sm font-semibold leading-relaxed">{h.desc}</p><label className="mt-3 block text-sm font-extrabold">Миний хариулт</label><textarea value={hwAnswers[h.id]||''} onChange={e=>setHwAnswers(p=>({...p,[h.id]:e.target.value}))} rows={3} placeholder="Хариултаа энд бичээрэй..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} onClick={()=>submitHomework(h)} className="btn-press mt-2 rounded-2xl bg-[#FF5C8A] px-5 py-3 font-extrabold text-white disabled:opacity-60"><Send size={16} className="mr-1 inline"/> Илгээх</button></article>))}</div>}
     </section>}
     {view==='class-chat'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap items-center gap-3"><span className="flex h-11 w-11 items-center justify-center rounded-full bg-[#FFD6E8] text-2xl">💬</span><div><p className="font-extrabold">Ангийн чат — {user.groupKey}</p><p className="text-xs font-bold text-[#8A5A6E]">Энэ чат зөвхөн {user.groupKey} бүлэгт харагдана</p></div><span className="ml-auto rounded-full bg-[#FFD6E8] px-3 py-1 text-xs font-extrabold text-[#C9184A]">{chatFiltered.length} мессеж</span></div><div className="mt-4 space-y-2">{chatFiltered.map((m,i)=>{ const mine=m.from===user.name; return <div key={i} className={`max-w-[85%] rounded-2xl px-3 py-2 text-sm font-semibold [overflow-wrap:anywhere] ${mine?'ml-auto bg-[#FF5C8A] text-white':'bg-[#FFF7FA]'}`}><p className="text-[11px] font-extrabold opacity-70">{m.from} • {m.time}</p>{m.text}</div> })}{chatFiltered.length===0&&<p className="py-6 text-center text-sm font-bold text-[#8A5A6E]">Одоохондоо мессеж алга. Эхний мессежээ бичээрэй! 💬</p>}</div><form onSubmit={sendClassChat} className="mt-4 flex gap-2"><input value={classChatText} onChange={e=>setClassChatText(e.target.value)} placeholder="Бүлгийнхэндээ мессеж бичих..." className="flex-1 rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press rounded-2xl bg-[#FF5C8A] px-4 py-3 font-extrabold text-white disabled:opacity-60"><Send size={18}/></button></form></div></section>}
     {view==='private-chat'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-4 shadow"><div className="flex items-center gap-3"><span className="flex h-11 w-11 items-center justify-center rounded-full bg-[#FFD6E8] text-2xl">👩‍🏫</span><div><p className="font-extrabold">Багш руу чат бичих</p><p className="text-xs font-bold text-[#8A5A6E]">Хувийн чат — зөвхөн та + багш харна</p></div></div><div className="mt-4 space-y-2">{myPrivateChat.map((m,i)=>(<div key={i} className={`max-w-[85%] rounded-2xl px-3 py-2 text-sm font-semibold [overflow-wrap:anywhere] ${m.fromUsername===user.username?'ml-auto bg-[#FF5C8A] text-white':'bg-[#FFF7FA]'}`}><p className="text-[11px] font-extrabold opacity-70">{m.from} • {m.time}</p>{m.text}</div>))}{myPrivateChat.length===0&&<p className="py-6 text-center text-sm font-bold text-[#8A5A6E]">Одоохондоо мессеж алга. Багш руу эхний мессежээ бичээрэй! 💬</p>}</div><form onSubmit={sendPrivateChat} className="mt-4 flex gap-2"><input value={privateText} onChange={e=>setPrivateText(e.target.value)} placeholder="Багш руу мессеж бичих..." className="flex-1 rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press rounded-2xl bg-[#FF5C8A] px-4 py-3 font-extrabold text-white disabled:opacity-60"><Send size={18}/></button></form></div></section>}
     {view==='attendance'&&renderAttendanceSummary(myAttendance,`Миний ирц 📅 — ${user.groupKey}`)}
     {view==='notices'&&renderNotices()}
     {view==='grades'&&renderGrades(myGrades,`Миний дүн 📊 — ${user.groupKey} бүлэг`)}
     {view==='textbooks'&&renderTextbooks(textbooksFiltered,`Сурах бичиг 📚 — ${user.groupKey} бүлэг`)}
     {view==='teacher-info'&&renderTeacherInfo()}
    </>}

    {/* PARENT — no class chat */}
    {user.role==='parent'&&<>
     {view==='child'&&<section className="mt-4"><div className="rounded-[32px] bg-white p-5 shadow"><div className="flex flex-wrap items-center gap-4"><span className="flex h-20 w-20 items-center justify-center rounded-[26px] bg-[#FFD6E8] text-5xl">🧒</span><div><h2 className="display text-3xl font-extrabold">{user.childName||'Миний хүүхэд'}</h2><p className="font-bold text-[#8A5A6E]">{user.groupKey} бүлэг • Сакура од 🌸 • {stars} од</p><div className="mt-2 flex gap-2"><Pill>Ирц: {childAttendance.length} бичлэг</Pill>{childGrades.length>0&&<Pill>Дундаж дүн: {(childGrades.reduce((s,g)=>s+g.score,0)/childGrades.length).toFixed(1)}</Pill>}</div></div><div className="ml-auto rounded-2xl bg-[#FFF7FA] p-3 text-center"><p className="text-2xl">📅</p><p className="text-xs font-bold">Хүүхдийн ирц</p><p className="font-extrabold">✅ {attendanceTotals(childAttendance).present} ирсэн</p></div></div>
     <div className="mt-5"><h3 className="font-extrabold">{user.groupKey} бүлгийн хичээл</h3>{filteredLessons.length===0 ? <p className="mt-2 rounded-2xl bg-[#FFF7FA] p-4 text-sm font-bold text-[#8A5A6E]">Одоогоор хичээл оруулагдаагүй байна, багш оруулахыг хүлээнэ үү</p> : <div className="mt-2 space-y-2">{filteredLessons.map(l=>(<div key={l.id} className="rounded-2xl bg-[#FFF7FA] p-3"><b>{l.title}</b><span className="ml-2 text-xs font-bold text-[#8A5A6E]">{l.subject} • {l.groupKey}</span></div>))}</div>}</div>
     </div></section>}
     {view==='child-attendance'&&renderAttendanceSummary(childAttendance,`Хүүхдийн ирц 📅 — ${user.childName||'Миний хүүхэд'} • ${user.groupKey}`)}
     {view==='grades'&&renderGrades(childGrades,`Хүүхдийн дүн 📊 — ${user.childName||'Миний хүүхэд'} • ${user.groupKey}`)}
     {view==='teacher-info'&&renderTeacherInfo()}
     
     {view==='notices'&&renderNotices()}
     {view==='private-chat'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-4 shadow"><div className="flex items-center gap-3"><span className="flex h-11 w-11 items-center justify-center rounded-full bg-[#FFD6E8] text-2xl">👩‍🏫</span><div><p className="font-extrabold">Багш руу чат бичих</p><p className="text-xs font-bold text-green-600">● Хувийн чат — зөвхөн та + багш харна</p></div></div><div className="mt-4 space-y-2">{myPrivateChat.map((m,i)=>(<div key={i} className={`max-w-[85%] rounded-2xl px-3 py-2 text-sm font-semibold [overflow-wrap:anywhere] ${m.fromUsername===user.username?'ml-auto bg-[#FFD6E8] text-[#3A2030]':'bg-[#FFF7FA]'}`}><p className="text-[11px] font-extrabold opacity-70">{m.from} • {m.time}</p>{m.text}</div>))}{myPrivateChat.length===0&&<p className="py-6 text-center text-sm font-bold text-[#8A5A6E]">Одоохондоо мессеж алга. Багш руу эхний мессежээ бичээрэй! 💬</p>}</div><form onSubmit={sendPrivateChat} className="mt-4 flex gap-2"><input value={privateText} onChange={e=>setPrivateText(e.target.value)} placeholder="Багш руу мессеж бичих..." className="flex-1 rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press rounded-2xl bg-[#FF5C8A] px-4 py-3 font-extrabold text-white disabled:opacity-60"><Send size={18}/></button></form></div></section>}
    </>}

    {/* TEACHER */}
    {user.role==='teacher'&&<>
     {view==='dashboard'&&<section className="mt-4"><h2 className="display text-3xl font-extrabold">Сайн байна уу, багшаа! 🌸</h2><div className="mt-4 grid gap-4 sm:grid-cols-2 lg:grid-cols-4"><Card><p className="text-3xl">📚</p><p className="display mt-1 text-2xl font-extrabold">{lessons.length} хичээл</p><p className="text-xs font-bold text-[#8A5A6E]">Нийт оруулсан</p></Card><Card><p className="text-3xl">📝</p><p className="display mt-1 text-2xl font-extrabold">{homeworks.length} даалгавар</p><p className="text-xs font-bold text-[#8A5A6E]">Идэвхтэй</p></Card><Card><p className="text-3xl">✅</p><p className="display mt-1 text-2xl font-extrabold">{subs.filter(s=>s.score!==null).length} шалгасан</p><p className="text-xs font-bold text-[#8A5A6E]">Илгээсэн даалгавар</p></Card><Card><p className="text-3xl">🎮</p><p className="display mt-1 text-2xl font-extrabold">{tests.length} тест</p><p className="text-xs font-bold text-[#8A5A6E]">Нийт асуулт</p></Card></div>
     {lessons.length===0 && <div className="mt-4 rounded-[28px] border border-dashed border-[#FF8FAB] bg-white p-5 text-center"><p className="font-extrabold">Одоогоор хичээл оруулагдаагүй байна</p><p className="mt-1 text-sm font-semibold text-[#8A5A6E]">“Хичээл нэмэх” хэсгээс анги + бүлгээ сонгож оруулаарай.</p></div>}
     <div className="mt-4 rounded-[28px] bg-white p-4 shadow"><h3 className="font-extrabold">Оруулсан хичээлүүд — бүлгээр</h3>{lessons.length===0 ? <p className="mt-2 text-sm font-bold text-[#8A5A6E]">Одоохондоо хоосон байна.</p> : <div className="mt-3 space-y-2">{lessons.map(l=>(<div key={l.id} className="flex flex-wrap items-center justify-between gap-2 rounded-xl bg-[#FFF7FA] px-3 py-2"><span className="font-bold">{l.title}</span><span className="text-xs font-extrabold text-[#C9184A]">{l.groupKey||l.grade} бүлэг • {l.subject}</span></div>))}</div>}</div>
     <div className="mt-4 rounded-[28px] bg-white p-4 shadow"><h3 className="font-extrabold">Сурагчид — бүгд ({students.length})</h3>{students.length===0 ? <p className="mt-2 text-sm font-bold text-[#8A5A6E]">Одоохондоо сурагч нэмэгдээгүй байна. “Сурагч нэмэх” хэсгээс нэмнэ үү.</p> : <div className="mt-3 space-y-2">{students.map(s=>(<div key={s.id} className="flex items-center justify-between rounded-xl bg-[#FFF7FA] px-3 py-2"><span className="font-bold [overflow-wrap:anywhere]">{s.name} • {s.groupKey} бүлэг</span><span className="font-extrabold text-[#FF5C8A]">📅 {attendance.filter(a=>a.studentId===s.id).length} ирц</span></div>))}</div>}</div>
     </section>}
     {view==='add-lesson'&&<section className="mt-4"><form onSubmit={addLesson} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">📚 Шинэ хичээл оруулах</h2><label className="mt-4 block text-sm font-extrabold">Гарчиг</label><input value={newLesson.title} onChange={e=>setNewLesson({...newLesson,title:e.target.value})} placeholder="Жишээ: Үгийн ай" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><div className="mt-3 grid gap-3 sm:grid-cols-3"><div><label className="block text-sm font-extrabold">Хичээл</label><select value={newLesson.subject} onChange={e=>setNewLesson({...newLesson,subject:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{SUBJECTS.map(s=><option key={s}>{s}</option>)}</select></div><div><label className="block text-sm font-extrabold">Анги</label><select value={newLesson.grade} onChange={e=>setNewLesson({...newLesson,grade:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div><div><label className="block text-sm font-extrabold">Бүлэг</label><select value={newLesson.group} onChange={e=>setNewLesson({...newLesson,group:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг — {newLesson.grade}{g}</option>)}</select></div></div><p className="mt-2 text-xs font-bold text-[#8A5A6E]">Энэ хичээлийг зөвхөн <b className="text-[#C9184A]">{newLesson.grade}{newLesson.group}</b> бүлэг харна.</p><label className="mt-3 block text-sm font-extrabold">Видео холбоос (YouTube холбоос - заавал биш)</label><input value={newLesson.videoUrl} onChange={e=>setNewLesson({...newLesson,videoUrl:e.target.value})} placeholder="Жишээ: https://www.youtube.com/watch?v=..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><label className="mt-3 block text-sm font-extrabold">Агуулга</label><textarea value={newLesson.content} onChange={e=>setNewLesson({...newLesson,content:e.target.value})} rows={5} placeholder="Хичээлийн тайлбар, жишээгээ бичээрэй..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">🌸 Хичээл нэмэх</button></form><div className="mt-4 grid gap-3">{lessons.slice(0,4).map(l=>(<div key={l.id} className="rounded-2xl bg-white p-3 shadow"><b>{l.title}</b><span className="ml-2 text-xs font-bold text-[#8A5A6E]">{l.subject} • {l.groupKey} бүлэг</span></div>))}</div></section>}
     {view==='add-test'&&<section className="mt-4"><form onSubmit={addTest} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">🎮 Шинэ тест үүсгэх</h2><div className="mt-4 grid gap-3 sm:grid-cols-2"><div><label className="block text-sm font-extrabold">Анги</label><select value={newTest.grade} onChange={e=>setNewTest({...newTest,grade:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div><div><label className="block text-sm font-extrabold">Бүлэг</label><select value={newTest.group} onChange={e=>setNewTest({...newTest,group:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг — {newTest.grade}{g}</option>)}</select></div></div><p className="mt-2 text-xs font-bold text-[#8A5A6E]">Энэ тестийг зөвхөн <b className="text-[#C9184A]">{newTest.grade}{newTest.group}</b> бүлэг харна.</p><label className="mt-4 block text-sm font-extrabold">Асуулт</label><input value={newTest.q} onChange={e=>setNewTest({...newTest,q:e.target.value})} placeholder="Асуултаа бичээрэй..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><div className="mt-3 grid gap-2 sm:grid-cols-2">{[0,1,2,3].map(i=>(<div key={i}><label className="block text-sm font-extrabold">{['А','Б','В','Г'][i]} сонголт</label><input value={[newTest.o1,newTest.o2,newTest.o3,newTest.o4][i]} onChange={e=>setNewTest({...newTest,[`o${i+1}`]:e.target.value} as any)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold [overflow-wrap:anywhere]"/></div>))}</div><label className="mt-3 block text-sm font-extrabold">Зөв хариулт</label><select value={newTest.correct} onChange={e=>setNewTest({...newTest,correct:Number(e.target.value)})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{[0,1,2,3].map(i=><option key={i} value={i}>{['А','Б','В','Г'][i]} сонголт</option>)}</select><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">✨ Тест үүсгэх</button></form><p className="mt-3 text-center text-sm font-bold text-[#8A5A6E]">Одоо нийт {tests.length} асуулт байна.</p></section>}
     {view==='add-hw'&&<section className="mt-4"><form onSubmit={addHomework} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">📝 Гэрийн даалгавар оруулах</h2><label className="mt-4 block text-sm font-extrabold">Гарчиг</label><input value={newHw.title} onChange={e=>setNewHw({...newHw,title:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><div className="mt-3 grid gap-3 sm:grid-cols-4"><div><label className="block text-sm font-extrabold">Хичээл</label><select value={newHw.subject} onChange={e=>setNewHw({...newHw,subject:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{SUBJECTS.map(s=><option key={s}>{s}</option>)}</select></div><div><label className="block text-sm font-extrabold">Анги</label><select value={newHw.grade} onChange={e=>setNewHw({...newHw,grade:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div><div><label className="block text-sm font-extrabold">Бүлэг</label><select value={newHw.group} onChange={e=>setNewHw({...newHw,group:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг — {newHw.grade}{g}</option>)}</select></div><div><label className="block text-sm font-extrabold">Хугацаа</label><input type="date" value={newHw.deadline} onChange={e=>setNewHw({...newHw,deadline:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold"/></div></div><p className="mt-2 text-xs font-bold text-[#8A5A6E]">Энэ даалгаврыг зөвхөн <b className="text-[#C9184A]">{newHw.grade}{newHw.group}</b> бүлэг харна.</p><label className="mt-3 block text-sm font-extrabold">Тайлбар</label><textarea value={newHw.desc} onChange={e=>setNewHw({...newHw,desc:e.target.value})} rows={4} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">📝 Даалгавар нэмэх</button></form></section>}
     {view==='grade-entry'&&<section className="mt-4"><form onSubmit={saveGrade} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">⭐ Дүн оруулах</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Оруулсан дүн сурагчийн “Миний дүн”, эцэг эхийн “Хүүхдийн дүн” хэсэгт шууд харагдана.</p><div className="mt-4 grid gap-3 sm:grid-cols-3"><div><label className="block text-sm font-extrabold">Анги / бүлэг</label><select value={gradeGroup} onChange={e=>{setGradeGroup(e.target.value); setGradeStudentId('');}} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{ALL_GROUP_KEYS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select></div><div><label className="block text-sm font-extrabold">Сурагч</label><select value={gradeStudentId} onChange={e=>setGradeStudentId(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold"><option value="">— Сурагч сонгох —</option>{gradeEntryStudents.map(s=>(<option key={s.id} value={s.id}>{s.name}</option>))}</select></div><div><label className="block text-sm font-extrabold">Хичээл</label><select value={gradeSubject} onChange={e=>setGradeSubject(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{SUBJECTS.map(s=><option key={s}>{s}</option>)}</select></div></div>{gradeEntryStudents.length===0&&<p className="mt-3 rounded-2xl bg-[#FFF7FA] p-3 text-sm font-bold text-[#8A5A6E]">{gradeGroup} бүлэгт сурагч алга.</p>}<label className="mt-4 block text-sm font-extrabold">Дүн 0–100</label><input type="number" min={0} max={100} value={gradeScore} onChange={e=>setGradeScore(e.target.value)} placeholder="Жишээ: 92" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold"/><label className="mt-3 block text-sm font-extrabold">Багшийн үнэлгээ / сэтгэгдэл</label><textarea value={gradeComment} onChange={e=>setGradeComment(e.target.value)} rows={3} placeholder="Сурагчийн ахиц, зөвлөмж..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">⭐ Дүн хадгалах</button>{gradeResult&&<p className="mt-2 text-center text-sm font-bold text-green-700">{gradeResult}</p>}</form><div className="mt-4 rounded-[28px] bg-white p-4 shadow"><h3 className="font-extrabold">Сүүлд оруулсан дүн — {gradeGroup} бүлэг</h3>{grades.filter(g=>g.groupKey===gradeGroup).length===0?<p className="mt-2 text-sm font-bold text-[#8A5A6E]">Одоогоор дүн оруулаагүй байна.</p>:<div className="mt-3 space-y-2">{grades.filter(g=>g.groupKey===gradeGroup).slice(0,10).map(g=>(<div key={g.id} className="flex flex-wrap items-center justify-between gap-2 rounded-xl bg-[#FFF7FA] px-3 py-2"><span className="font-bold [overflow-wrap:anywhere]">{g.studentName} • {g.subject}</span><span className="text-sm font-extrabold text-[#C9184A]">{g.score} • {g.date}</span></div>))}</div>}</div></section>}
     {view==='add-textbook'&&<section className="mt-4"><form onSubmit={addTextbook} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">📚 Сурах бичиг оруулах</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Сурах бичгийг зөвхөн багш оруулна. Сурагчид зөвхөн өөрийн анги, бүлгийн сурах бичгийг харна.</p><label className="mt-4 block text-sm font-extrabold">Сурах бичгийн нэр</label><input value={newTextbook.title} onChange={e=>setNewTextbook({...newTextbook,title:e.target.value})} placeholder="Жишээ: Монгол хэл — 6-р анги" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><div className="mt-3 grid gap-3 sm:grid-cols-3"><div><label className="block text-sm font-extrabold">Хичээл</label><select value={newTextbook.subject} onChange={e=>setNewTextbook({...newTextbook,subject:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{SUBJECTS.map(s=><option key={s}>{s}</option>)}</select></div><div><label className="block text-sm font-extrabold">Анги</label><select value={newTextbook.grade} onChange={e=>setNewTextbook({...newTextbook,grade:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div><div><label className="block text-sm font-extrabold">Бүлэг</label><select value={newTextbook.group} onChange={e=>setNewTextbook({...newTextbook,group:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг — {newTextbook.grade}{g}</option>)}</select></div></div><p className="mt-2 text-xs font-bold text-[#8A5A6E]">Энэ сурах бичгийг зөвхөн <b className="text-[#C9184A]">{newTextbook.grade}{newTextbook.group}</b> бүлэг харна.</p><label className="mt-3 block text-sm font-extrabold">Тайлбар</label><textarea value={newTextbook.desc} onChange={e=>setNewTextbook({...newTextbook,desc:e.target.value})} rows={4} placeholder="Сурах бичгийн тайлбар..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><label className="mt-3 block text-sm font-extrabold">Холбоос (PDF / Drive холбоос — заавал биш)</label><input value={newTextbook.link} onChange={e=>setNewTextbook({...newTextbook,link:e.target.value})} placeholder="Жишээ: https://drive.google.com/..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">📚 Сурах бичиг нэмэх</button></form>{renderTextbooks(textbooks,`Оруулсан сурах бичиг — бүгд`,true)}{pendingTextbookDelete&&<div className="mt-4 rounded-2xl border-2 border-red-200 bg-red-50 p-4"><p className="font-extrabold text-red-700">Устгахыг баталгаажуулах уу?</p><p className="mt-1 text-sm font-bold leading-relaxed [overflow-wrap:anywhere]">{pendingTextbookDelete.title} ({pendingTextbookDelete.groupKey}) — энэ сурах бичиг устгагдана.</p><div className="mt-3 flex flex-wrap gap-2"><button disabled={loading} onClick={confirmDeleteTextbook} className="btn-press rounded-2xl bg-red-600 px-5 py-3 font-extrabold text-white disabled:opacity-60">Тийм, устгах</button><button onClick={()=>setPendingTextbookDelete(null)} className="btn-press rounded-2xl bg-white px-5 py-3 font-extrabold text-[#3A2030]">Болих</button></div></div>}</section>}
     {view==='teacher-info'&&renderTeacherInfo()}
     {view==='grading'&&<section className="mt-4"><h2 className="display text-3xl font-extrabold">Шалгах & Үнэлэх ✅</h2>{subs.length===0 ? <p className="mt-4 rounded-[28px] bg-white p-5 text-center font-bold text-[#8A5A6E] shadow">Одоохондоо илгээсэн даалгавар алга.</p> : <div className="mt-4 space-y-3">{subs.map(s=>(<article key={s.id} className="rounded-[24px] bg-white p-4 shadow"><div className="flex flex-wrap justify-between gap-2"><div><h3 className="font-extrabold">{s.student} — {s.homework}</h3><p className="text-xs font-bold text-[#8A5A6E]">{s.date} • {s.score!==null?`Оноо: ${s.score} ⭐`:'Шалгагдаагүй'}</p></div><span className={`rounded-full px-3 py-1 text-xs font-extrabold ${s.score!==null?'bg-green-100 text-green-700':'bg-[#FFD6E8] text-[#C9184A]'}`}>{s.score!==null?'Үнэлэгдсэн':'Хүлээгдэж байна'}</span></div><p className="mt-2 rounded-xl bg-[#FFF7FA] p-3 text-sm font-semibold [overflow-wrap:anywhere]">Хариулт: {s.answer}</p><div className="mt-3 grid gap-2 sm:grid-cols-[120px_1fr_auto]"><input type="number" min={0} max={100} placeholder="Оноо 0–100" value={gradeInputs[s.id]?.score||''} onChange={e=>setGradeInputs(p=>({...p,[s.id]:{...(p[s.id]||{comment:''}),score:e.target.value}}))} className="rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold"/><input placeholder="Сэтгэгдэл бичих..." value={gradeInputs[s.id]?.comment||''} onChange={e=>setGradeInputs(p=>({...p,[s.id]:{...(p[s.id]||{score:''}),comment:e.target.value}}))} className="rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} onClick={()=>gradeSubmission(s)} className="btn-press rounded-2xl bg-[#FF5C8A] px-5 py-3 font-extrabold text-white disabled:opacity-60">⭐ Үнэлэх</button></div>{s.comment&&<p className="mt-2 text-sm font-semibold text-[#8A5A6E]">Сэтгэгдэл: {s.comment}</p>}</article>))}</div>}</section>}
     {view==='add-notice'&&<section className="mt-4"><form onSubmit={addNotice} className="rounded-[28px] bg-white p-5 shadow"><h2 className="display text-2xl font-extrabold">📣 Мэдэгдэл оруулах</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Нийтэлсэн мэдэгдлийг багш, сурагч, эцэг эх бүгд “Мэдэгдэл” хэсгээс харна.</p><label className="mt-4 block text-sm font-extrabold">Гарчиг</label><input value={newNotice.title} onChange={e=>setNewNotice({...newNotice,title:e.target.value})} placeholder="Жишээ: Эцэг эхийн хурал" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/><label className="mt-3 block text-sm font-extrabold">Агуулга</label><textarea value={newNotice.text} onChange={e=>setNewNotice({...newNotice,text:e.target.value})} rows={5} placeholder="Мэдэгдлийн агуулгаа бичээрэй..." className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] p-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">📣 Мэдэгдэл нийтлэх</button></form>{notices.length===0 ? <p className="mt-4 rounded-[28px] bg-white p-5 text-center font-bold text-[#8A5A6E] shadow">Одоогоор мэдэгдэл алга</p> : <div className="mt-4 space-y-3">{notices.map((n,i)=>(<div key={n.id||i} className="rounded-2xl bg-white p-3 shadow"><b className="[overflow-wrap:anywhere]">{n.title}</b><p className="mt-1 text-sm font-semibold [overflow-wrap:anywhere]">{n.text}</p></div>))}</div>}</section>}
     {view==='notices'&&renderNotices()}
     {view==='students'&&<section className="mt-4"><h2 className="display text-3xl font-extrabold">Сурагч нэмэх 🧒</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Сурагчдыг зөвхөн багш нэмнэ. Бүртгүүлсэн хүүхэд ирцэд автоматаар гарна — энд зөвхөн бүртгүүлээгүй хүүхдийг нэмнэ. Нэр нь сурагчийн бүртгэлийн нэртэй яг таарч байх ёстой — тэгж байж сурагч өөрийн ирцээ харна.</p><form onSubmit={addStudent} className="mt-4 rounded-[28px] bg-white p-5 shadow"><div className="grid gap-3 sm:grid-cols-[1fr_140px_140px]"><div><label className="block text-sm font-extrabold">Сурагчийн бүтэн нэр</label><input value={newStudent.name} onChange={e=>setNewStudent({...newStudent,name:e.target.value})} placeholder="Жишээ: Болд Ану" className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold [overflow-wrap:anywhere]"/></div><div><label className="block text-sm font-extrabold">Анги</label><select value={newStudent.grade} onChange={e=>setNewStudent({...newStudent,grade:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GRADES.map(g=><option key={g} value={g}>{g}-р анги</option>)}</select></div><div><label className="block text-sm font-extrabold">Бүлэг</label><select value={newStudent.group} onChange={e=>setNewStudent({...newStudent,group:e.target.value})} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{GROUPS.map(g=><option key={g} value={g}>{g} бүлэг — {newStudent.grade}{g}</option>)}</select></div></div><button disabled={loading} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60"><UserPlus size={18} className="mr-1 inline"/> Сурагч нэмэх</button></form><div className="mt-4 rounded-[28px] bg-white p-4 shadow"><h3 className="font-extrabold">Бүх сурагчид — {managedStudents.length} (бүртгүүлсэн + гараар нэмсэн)</h3><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Энд жагссан сурагчид Ирц хэсэгт шууд гарна.</p>{managedStudents.length===0 ? <p className="mt-2 text-sm font-bold text-[#8A5A6E]">Одоохондоо сурагч алга. Эхэндээ нэр огт байхгүй — дээрх маягтаар нэмнэ үү.</p> : <div className="mt-3 space-y-2">{managedStudents.map(s=>(<div key={s.id} className="flex items-center justify-between gap-2 rounded-2xl bg-[#FFF7FA] px-4 py-3"><span className="font-extrabold [overflow-wrap:anywhere]">🧒 {s.name} • {s.groupKey} бүлэг{s.userId?' • Бүртгүүлсэн':''}</span><button disabled={loading} onClick={()=>setPendingDelete(s)} className="btn-press flex shrink-0 items-center gap-1 rounded-full bg-red-50 px-3 py-2 text-sm font-extrabold text-red-600"><Trash2 size={15}/> Устгах</button></div>))}</div>}{pendingDelete&&<div className="mt-4 rounded-2xl border-2 border-red-200 bg-red-50 p-4"><p className="font-extrabold text-red-700">Устгахыг баталгаажуулах уу?</p><p className="mt-1 text-sm font-bold leading-relaxed [overflow-wrap:anywhere]">{pendingDelete.name} ({pendingDelete.groupKey}) — Түүний нэвтрэх нэр, нууц үг, эцэг эхийн эрх, ирц, дүн бүгд устах болно. Энэ үйлдлийг буцаах боломжгүй.</p><div className="mt-3 flex flex-wrap gap-2"><button disabled={loading} onClick={confirmDeleteStudent} className="btn-press rounded-2xl bg-red-600 px-5 py-3 font-extrabold text-white disabled:opacity-60">Тийм, устгах</button><button onClick={()=>setPendingDelete(null)} className="btn-press rounded-2xl bg-white px-5 py-3 font-extrabold text-[#3A2030]">Болих</button></div></div>}</div></section>}
     {view==='attendance'&&<section className="mt-4"><h2 className="display text-3xl font-extrabold">Ирц бүртгэх 📅</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">Бүртгүүлсэн хүүхдүүд ирцэд автоматаар гарна — дахин нэр нэмж оруулах шаардлагагүй. Бүлэг + огноо + хичээл сонгоод, сурагч тус бүрд 4 төлөвөөс нэгийг сонгоно. Нэг сурагчийг нэг өдөр, нэг хичээл дээр дахин бүртгэвэл сүүлийнх нь хадгалагдана.</p>
     <div className="mt-4 rounded-[28px] bg-white p-4 shadow"><div className="grid gap-3 sm:grid-cols-3"><div><label className="block text-sm font-extrabold">Бүлэг сонгох</label><select value={attendanceGroup} onChange={e=>setAttendanceGroup(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{ALL_GROUP_KEYS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select></div><div><label className="block text-sm font-extrabold">Огноо</label><input type="date" value={attendanceDate} onChange={e=>setAttendanceDate(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold"/></div><div><label className="block text-sm font-extrabold">Хичээл</label><select value={attendanceSubject} onChange={e=>setAttendanceSubject(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-3 font-bold">{SUBJECTS.map(s=><option key={s}>{s}</option>)}</select></div></div>
     {attendanceGroupStudents.length===0 ? <p className="mt-4 rounded-2xl bg-[#FFF7FA] p-4 text-center text-sm font-bold text-[#8A5A6E]">{attendanceGroup} бүлэгт сурагч алга. Эхлээд “Сурагч нэмэх” хэсгээс нэмнэ үү.</p> :
     <div className="mt-4 space-y-2">{attendanceGroupStudents.map(st=>(<div key={st.id} className="rounded-2xl bg-[#FFF7FA] p-3"><div className="flex flex-wrap items-center justify-between gap-2"><span className="font-extrabold [overflow-wrap:anywhere]">🧒 {st.name}</span><span className="text-xs font-bold text-[#8A5A6E]">{st.groupKey} • {attendanceDate} • {attendanceSubject}</span></div><div className="mt-2 grid grid-cols-2 gap-2 sm:grid-cols-4">{ATTENDANCE_STATUSES.map(opt=>(<button key={opt.key} type="button" onClick={()=>setAttendanceDraft(p=>({...p,[st.id]:opt.key}))} className={`btn-press rounded-xl border-2 px-2 py-2 text-sm font-extrabold ${attendanceDraft[st.id]===opt.key?'border-[#FF5C8A] bg-[#FFD6E8] text-[#C9184A]':'border-[#FFD6E8] bg-white'}`}>{opt.emoji} {opt.label}</button>))}</div></div>))}</div>}
     <button disabled={loading} onClick={saveAttendance} className="btn-press mt-4 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white disabled:opacity-60">✅ Ирц хадгалах</button>{attendanceResult&&<p className="mt-2 text-center text-sm font-bold text-green-700">{attendanceResult}</p>}{notice&&<p className="mt-2 text-center font-bold text-green-600">{notice}</p>}</div>
     <div className="mt-4 rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap items-center justify-between gap-2"><h3 className="font-extrabold">Ирцийн түүх — бүх бүлэг, бүх хичээл ({attendance.length})</h3><select value={attendanceHistoryGroup} onChange={e=>setAttendanceHistoryGroup(e.target.value)} className="rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-3 py-2 text-sm font-bold"><option value="all">Бүх бүлэг</option>{ALL_GROUP_KEYS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select></div>{renderAttendanceTable(attendanceHistory)}</div>
     </section>}
     {view==='class-chat'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap items-center gap-3"><span className="flex h-11 w-11 items-center justify-center rounded-full bg-[#FFD6E8] text-2xl">💬</span><div><p className="font-extrabold">Ангийн чат</p><p className="text-xs font-bold text-[#8A5A6E]">Бүлэг сонгож, тэр бүлгийн чатыг харж, мессеж бичнэ</p></div></div><label className="mt-4 block text-sm font-extrabold">Бүлэг сонгох</label><select value={teacherChatGroup} onChange={e=>setTeacherChatGroup(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold">{ALL_GROUP_KEYS.map(g=><option key={g} value={g}>{g} бүлэг</option>)}</select><p className="mt-2 text-sm font-bold text-[#C9184A]">Одоо харж байгаа чат: {teacherChatGroup} бүлэг • {chatFiltered.length} мессеж</p><div className="mt-4 space-y-2">{chatFiltered.map((m,i)=>(<div key={i} className={`max-w-[85%] rounded-2xl px-3 py-2 text-sm font-semibold [overflow-wrap:anywhere] ${m.from===user.name?'ml-auto bg-[#FF5C8A] text-white':'bg-[#FFF7FA]'}`}><p className="text-[11px] font-extrabold opacity-70">{m.from} • {m.time}</p>{m.text}</div>))}{chatFiltered.length===0&&<p className="py-6 text-center text-sm font-bold text-[#8A5A6E]">{teacherChatGroup} бүлэгт одоохондоо мессеж алга.</p>}</div><form onSubmit={sendClassChat} className="mt-4 flex gap-2"><input value={classChatText} onChange={e=>setClassChatText(e.target.value)} placeholder={`${teacherChatGroup} бүлэгт мессеж бичих...`} className="flex-1 rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press rounded-2xl bg-[#FF5C8A] px-4 py-3 font-extrabold text-white disabled:opacity-60"><Send size={18}/></button></form></div></section>}
     {view==='private-chat'&&<section className="mt-4"><div className="rounded-[28px] bg-white p-4 shadow"><div className="flex flex-wrap items-center gap-3"><span className="flex h-11 w-11 items-center justify-center rounded-full bg-[#FFD6E8] text-2xl">💬</span><div><p className="font-extrabold">Хувийн чат — ирсэн мессеж</p><p className="text-xs font-bold text-[#8A5A6E]">Хүн тус бүрээр харж, хариу бичнэ. Бусад эцэг эх / сурагч энэ чатыг харахгүй.</p></div></div><label className="mt-4 block text-sm font-extrabold">Хүн сонгох</label><select value={privateThread} onChange={e=>setPrivateThread(e.target.value)} className="mt-1 w-full rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-bold"><option value="">— Хүн сонгоно уу —</option>{privateThreads.map(t=>(<option key={t.threadId} value={t.threadId}>{t.from} (@{t.threadId})</option>))}</select>{privateThreads.length===0&&<p className="mt-2 text-sm font-bold text-[#8A5A6E]">Одоохондоо хувийн мессеж ирээгүй байна.</p>}{privateThread&&<><div className="mt-4 space-y-2">{myPrivateChat.map((m,i)=>(<div key={i} className={`max-w-[85%] rounded-2xl px-3 py-2 text-sm font-semibold [overflow-wrap:anywhere] ${m.fromUsername===user.username?'ml-auto bg-[#FF5C8A] text-white':'bg-[#FFF7FA]'}`}><p className="text-[11px] font-extrabold opacity-70">{m.from} • {m.time}</p>{m.text}</div>))}{myPrivateChat.length===0&&<p className="py-4 text-center text-sm font-bold text-[#8A5A6E]">Энэ хүнтэй одоохондоо мессеж алга.</p>}</div><form onSubmit={sendPrivateChat} className="mt-4 flex gap-2"><input value={privateText} onChange={e=>setPrivateText(e.target.value)} placeholder="Хариу бичих..." className="flex-1 rounded-2xl border-2 border-[#FFD6E8] bg-[#FFF7FA] px-4 py-3 font-semibold [overflow-wrap:anywhere]"/><button disabled={loading} className="btn-press rounded-2xl bg-[#FF5C8A] px-4 py-3 font-extrabold text-white disabled:opacity-60"><Send size={18}/></button></form></>}</div></section>}
    </>}
    <footer className="mt-6 flex flex-wrap items-center justify-between gap-2 rounded-[24px] bg-white px-4 py-3 text-xs font-bold text-[#8A5A6E] shadow"><span>🌸 Jumie — Монгол хэл, Уран зохиол, Монгол бичиг</span><span className="flex items-center gap-1"><Target size={14}/> Сурах нь гэрэл ✨</span></footer>
   </main>
  </div>
  </>)}
  {selectedLesson&&<div className="fixed inset-0 z-50 overflow-y-auto bg-black/40 pt-[max(1rem,var(--safe-area-inset-top))] pb-6 px-4"><div className="mx-auto flex min-h-full items-center justify-center"><div className="w-full max-w-2xl rounded-[32px] bg-white p-5 shadow-2xl pop sm:p-6"><div className="flex items-start justify-between gap-3"><div><span className="text-5xl">{selectedLesson.emoji}</span><h2 className="display mt-2 text-3xl font-extrabold leading-tight [overflow-wrap:anywhere]">{selectedLesson.title}</h2><p className="mt-1 text-sm font-bold text-[#8A5A6E]">{selectedLesson.subject} • {selectedLesson.groupKey} бүлэг • {selectedLesson.minutes} минут</p></div><button onClick={()=>setSelectedLesson(null)} className="shrink-0 rounded-full bg-[#FFD6E8] px-3 py-2 font-extrabold">✕</button></div><p className="mt-4 leading-relaxed font-semibold [overflow-wrap:anywhere]">{selectedLesson.content}</p>{selectedLesson.subject==='Монгол бичиг'&&<div className="mt-4 rounded-2xl bg-[#FFF7FA] p-4"><p className="font-extrabold">Босоо бичгийн жишээ:</p><p className="vertical-mongol mt-2 h-36 text-2xl font-bold">ᠮᠣᠩᠭᠣᠯ ᠪᠢᠴᠢᠭ ᠪᠣᠯ ᠮᠢᠨᠦ ᠪᠠᠬᠠᠷᠬᠠᠯ</p><p className="text-sm font-semibold text-[#8A5A6E]">“Монгол бичиг бол миний бахархал”</p></div>}{selectedLesson.videoUrl ? <div className="mt-4 rounded-2xl bg-[#FFD6E8] p-4"><p className="font-extrabold">🎬 Хичээлийн видео</p><a href={selectedLesson.videoUrl} target="_blank" rel="noopener noreferrer" className="btn-press mt-2 inline-block rounded-2xl bg-[#FF5C8A] px-5 py-3 font-extrabold text-white">▶ Видео үзэх</a><p className="mt-2 text-sm font-semibold [overflow-wrap:anywhere]">{selectedLesson.videoUrl}</p></div> : <div className="mt-4 rounded-2xl bg-[#FFF7FA] p-4"><p className="text-sm font-semibold text-[#8A5A6E]">Энэ хичээлд видео оруулаагүй байна.</p></div>}<button onClick={()=>{setSelectedLesson(null); setView('test');}} className="btn-press mt-5 w-full rounded-2xl bg-[#FF5C8A] py-4 font-extrabold text-white">Тест бөглөх →</button></div></div></div>}
  {toast&&<div className="fixed bottom-4 left-1/2 z-[60] -translate-x-1/2 rounded-full bg-[#3A2030] px-5 py-3 font-bold text-white shadow-2xl max-w-[92vw] text-center">{toast}</div>}
 </div>
}
