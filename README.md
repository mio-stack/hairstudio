import React, { useState, useMemo } from 'react';
// 👇 修正重點：這裡補上了 "Calendar as CalendarIcon"，解決您的紅字錯誤
import { Calendar, Users, Grid, ChevronRight, TrendingUp, Plus, Minus, CheckCircle, Check, X, Trash2, Edit2, Camera, Calculator as CalcIcon, ExternalLink, Calendar as CalendarIcon, ShoppingCart, ArrowLeft } from 'lucide-react';

// --- 樣式設定 ---
const styles = {
  container: {
    fontFamily: '"Noto Sans JP", sans-serif',
    backgroundColor: '#EBE7E0',
    color: '#8A5E3F',
    minHeight: '100vh',
    paddingBottom: '80px',
    maxWidth: '480px',
    margin: '0 auto',
    position: 'relative',
    boxShadow: '0 0 20px rgba(0,0,0,0.1)'
  },
  card: {
    backgroundColor: '#F5F3F0',
    borderRadius: '12px',
    padding: '16px',
    margin: '0 20px 12px 20px',
    boxShadow: '0 2px 5px rgba(0,0,0,0.05)',
    border: '1px solid rgba(189, 183, 177, 0.3)'
  },
  nav: {
    position: 'fixed', bottom: 0, left: '50%', transform: 'translateX(-50%)', width: '100%', maxWidth: '480px',
    backgroundColor: 'rgba(235, 231, 224, 0.95)', borderTop: '1px solid rgba(189, 183, 177, 0.3)',
    display: 'flex', justifyContent: 'space-around', padding: '12px 0', zIndex: 100
  },
  btnPrimary: {
    backgroundColor: '#6E824A', color: 'white', border: 'none', padding: '12px', borderRadius: '8px',
    width: '100%', display: 'flex', alignItems: 'center', justifyContent: 'center', gap: '8px',
    cursor: 'pointer', marginTop: '10px', fontWeight: 'bold', fontSize: '14px'
  },
  btnOutline: {
    backgroundColor: 'transparent', border: '1px solid #6E824A', color: '#6E824A', padding: '6px 12px',
    borderRadius: '6px', fontSize: '12px', cursor: 'pointer', display: 'inline-flex', alignItems: 'center', gap: '4px'
  },
  tabBtnBase: {
    flex: 1, padding: '8px', textAlign: 'center', cursor: 'pointer', transition: 'all 0.3s',
    borderBottom: '1px solid transparent', color: '#8A5E3F'
  },
  tabBtnActive: { borderBottom: '2px solid #6E824A', color: '#6E824A', fontWeight: 'bold' },
  input: {
    width: '100%', padding: '10px', borderRadius: '6px', border: '1px solid #BDB7B1',
    outline: 'none', fontSize: '14px', background: '#fff', marginBottom: '8px', boxSizing: 'border-box'
  },
  label: { fontSize: '12px', color: '#8A5E3F', fontWeight: 'bold', marginBottom: '4px', display: 'block' }
};

// --- 小工具：簡易計算機 ---
const Calculator = ({ onConfirm, onCancel, initialValue }) => {
  const [display, setDisplay] = useState(initialValue || '');
  const handlePress = (val) => {
    if (val === 'C') setDisplay('');
    else if (val === '=') { try { setDisplay(eval(display).toString()); } catch { setDisplay('Error'); } } 
    else { setDisplay(prev => prev + val); }
  };
  return (
    <div style={{background:'#fff', padding:'10px', borderRadius:'8px', marginTop:'10px', border:'1px solid #ccc', zIndex:50, position:'relative'}}>
      <div style={{background:'#eee', padding:'10px', textAlign:'right', fontSize:'20px', marginBottom:'10px', borderRadius:'4px', height:'45px'}}>{display || '0'}</div>
      <div style={{display:'grid', gridTemplateColumns:'repeat(4, 1fr)', gap:'8px'}}>
        {['7','8','9','/', '4','5','6','*', '1','2','3','-', 'C','0','=','+'].map(btn => (
          <button key={btn} onClick={() => handlePress(btn)} style={{padding:'10px', borderRadius:'4px', border:'none', background:'#f0f0f0', fontWeight:'bold', fontSize:'16px'}}>{btn}</button>
        ))}
      </div>
      <div style={{display:'flex', gap:'10px', marginTop:'10px'}}>
        <button onClick={onCancel} style={{flex:1, padding:'8px', border:'1px solid #ccc', borderRadius:'4px', background:'white'}}>取消</button>
        <button onClick={() => onConfirm(parseInt(display) || 0)} style={{flex:1, padding:'8px', border:'none', borderRadius:'4px', background:'#6E824A', color:'white'}}>確認</button>
      </div>
    </div>
  );
};

// --- 子組件：預約頁面 ---
const BookingPage = ({ bookings = [], members = [], products = [], onAddManualBooking, onCheckout, onCancelCheckout }) => {
  const [editingId, setEditingId] = useState(null);
  
  // 結帳相關狀態
  const [editTask, setEditTask] = useState('');
  const [editPrice, setEditPrice] = useState('');
  const [selectedMemberId, setSelectedMemberId] = useState('');
  const [cart, setCart] = useState([]); 
  const [showCalc, setShowCalc] = useState(false);
  
  // 新增預約相關狀態
  const [isAdding, setIsAdding] = useState(false);
  const [newBooking, setNewBooking] = useState({ memberId: '', name: '', date: '', time: '', task: '' });

  // 選擇會員自動帶入姓名
  const handleSelectMemberForNew = (e) => {
    const mId = e.target.value;
    const member = members.find(m => m.id == mId);
    setNewBooking({ ...newBooking, memberId: mId, name: member ? member.name : '' });
  };

  const submitNewBooking = () => {
    if(!newBooking.name || !newBooking.date || !newBooking.time) return alert("請輸入完整日期、時間與姓名");
    onAddManualBooking(newBooking);
    setIsAdding(false);
    setNewBooking({ memberId: '', name: '', date: '', time: '', task: '' });
  };

  // Google Calendar 連結 (使用 URL Scheme，免 API Key)
  const openGoogleCalendar = (booking) => {
    if (!booking.date || !booking.time) return alert("資料不完整");
    const startDateTime = booking.date.replace(/-/g, '') + 'T' + booking.time.replace(':', '') + '00';
    let endHour = parseInt(booking.time.split(':')[0]) + 2; // 預設 2 小時
    const endDateTime = booking.date.replace(/-/g, '') + 'T' + (endHour < 10 ? '0'+endHour : endHour) + booking.time.split(':')[1] + '00';
    
    const title = encodeURIComponent(`FENG HAIR: ${booking.task} - ${booking.name}`);
    const details = encodeURIComponent(`顧客：${booking.name}\n項目：${booking.task}`);
    const location = encodeURIComponent("FENG HAIR STUDIO");
    
    window.open(`https://calendar.google.com/calendar/render?action=TEMPLATE&text=${title}&details=${details}&location=${location}&dates=${startDateTime}/${endDateTime}`, '_blank');
  };

  const startCheckout = (booking) => {
    setEditingId(booking.id);
    setEditTask(booking.task);
    setEditPrice(booking.price || ''); // 預設帶入 0 或原價
    setSelectedMemberId(booking.memberPaid || '');
    setCart([]); 
    setShowCalc(false);
  };

  const addToCart = (productId) => {
    const product = products.find(p => p.id == productId);
    if (product) {
      if (product.stock <= 0) return alert("庫存不足！");
      setCart([...cart, product]);
    }
  };

  const removeFromCart = (index) => {
    const newCart = [...cart];
    newCart.splice(index, 1);
    setCart(newCart);
  };

  const totalPrice = (parseInt(editPrice) || 0) + cart.reduce((sum, p) => sum + p.price, 0);

  const confirmCheckout = () => {
    if (!editPrice || !editTask) return alert("請輸入服務內容與金額");
    onCheckout(editingId, editTask, parseInt(editPrice), selectedMemberId, cart);
    setEditingId(null);
  };

  const handleUndo = (booking) => {
    if(window.confirm(`確定要取消「${booking.name}」的結帳嗎？\n金額、紅利與庫存將會還原。`)){
      onCancelCheckout(booking.id, booking.servicePrice, booking.memberPaid, booking.purchasedProducts || []);
    }
  };

  return (
    <div style={{paddingTop: '20px'}}>
      <div style={{display:'flex', justifyContent:'space-between', padding:'0 20px 10px'}}>
        <h2 style={{fontSize:'20px', fontWeight:'bold'}}>予約管理</h2>
        <span style={{fontSize:'12px', background:'#6E824A', color:'white', padding:'4px 10px', borderRadius:'15px'}}>Today</span>
      </div>
      
      {/* 新增預約表單 */}
      <div style={{padding:'0 20px', marginBottom:'15px'}}>
        {isAdding ? (
          <div style={{...styles.card, border:'2px solid #6E824A', background:'white'}}>
            <h3 style={{fontWeight:'bold', marginBottom:'10px', color:'#6E824A'}}>新增預約單</h3>
            <label style={styles.label}>1. 快速選擇會員 (可選)</label>
            <select style={styles.input} value={newBooking.memberId} onChange={handleSelectMemberForNew}>
              <option value="">-- 散客 --</option>
              {members.map(m => <option key={m.id} value={m.id}>{m.name}</option>)}
            </select>
            <label style={styles.label}>2. 顧客姓名</label>
            <input style={styles.input} value={newBooking.name} onChange={e=>setNewBooking({...newBooking, name:e.target.value})} />
            
            <div style={{display:'grid', gridTemplateColumns:'1.5fr 1fr', gap:'10px'}}>
              <div><label style={styles.label}>日期</label><input type="date" style={styles.input} value={newBooking.date} onChange={e=>setNewBooking({...newBooking, date:e.target.value})} /></div>
              <div><label style={styles.label}>時間</label><input type="time" style={styles.input} value={newBooking.time} onChange={e=>setNewBooking({...newBooking, time:e.target.value})} /></div>
            </div>
            
            <label style={styles.label}>服務項目</label>
            <input style={styles.input} placeholder="例如: 剪髮" value={newBooking.task} onChange={e=>setNewBooking({...newBooking, task:e.target.value})} />
            
            <div style={{display:'flex', gap:'10px'}}>
              <button onClick={()=>setIsAdding(false)} style={{...styles.btnPrimary, background:'#ccc'}}>取消</button>
              <button onClick={submitNewBooking} style={styles.btnPrimary}>確認新增</button>
            </div>
          </div>
        ) : (
          <button style={styles.btnPrimary} onClick={() => setIsAdding(true)}><Plus size={16}/> 新增預約</button>
        )}
      </div>

      {bookings.length === 0 ? (
        <div style={{textAlign:'center', padding:'20px', opacity:0.6}}>尚無預約</div>
      ) : (
        bookings.map((item) => (
          <div key={item.id} style={styles.card}>
            <div style={{display:'flex', justifyContent:'space-between', alignItems:'flex-start'}}>
              <div style={{width:'50px'}}>
                <div style={{fontSize:'18px', fontWeight:'bold', color:'#8A5E3F'}}>{item.time}</div>
                <div style={{fontSize:'10px', color:'#888'}}>{item.date ? item.date.slice(5) : ''}</div>
              </div>
              
              <div style={{flex:1, marginLeft:'10px', paddingLeft:'15px', borderLeft:'2px solid #DBC4A5'}}>
                <div style={{fontWeight:'bold'}}>{item.name}</div>
                
                {editingId === item.id ? (
                  // === 結帳模式 ===
                  <div style={{marginTop:'12px', borderTop:'1px dashed #ccc', paddingTop:'8px'}}>
                    <label style={styles.label}>1. 服務金額</label>
                    <div style={{display:'flex', alignItems:'center', gap:'5px', marginBottom:'8px'}}>
                      <input type="number" value={editPrice} onChange={e => setEditPrice(e.target.value)} placeholder="0" style={{...styles.input, marginBottom:0}} />
                      <button onClick={() => setShowCalc(true)} style={{background:'#DBC4A5', border:'none', borderRadius:'4px', padding:'8px', color:'white'}}><CalcIcon size={16}/></button>
                    </div>
                    {showCalc && <Calculator initialValue={editPrice} onConfirm={(v)=>{setEditPrice(v); setShowCalc(false)}} onCancel={() => setShowCalc(false)} />}
                    
                    <label style={styles.label}>2. 加購商品 (扣庫存)</label>
                    <select style={styles.input} onChange={(e) => { if(e.target.value) addToCart(e.target.value); }}>
                      <option value="">+ 選擇商品</option>
                      {products.map(p => (
                        <option key={p.id} value={p.id} disabled={p.stock <= 0}>{p.name} (${p.price})</option>
                      ))}
                    </select>
                    {cart.map((p, idx) => (
                      <div key={idx} style={{display:'flex', justifyContent:'space-between', fontSize:'12px', marginBottom:'4px', background:'#eee', padding:'4px', borderRadius:'4px'}}>
                        <span>{p.name}</span><span>${p.price} <X size={12} style={{cursor:'pointer'}} onClick={()=>removeFromCart(idx)}/></span>
                      </div>
                    ))}

                    <div style={{textAlign:'right', fontWeight:'bold', margin:'10px 0', color:'#6E824A'}}>總計: ${totalPrice}</div>

                    <label style={styles.label}>3. 會員歸戶</label>
                    <select value={selectedMemberId} onChange={e => setSelectedMemberId(e.target.value)} style={{...styles.input, marginBottom:'10px'}}>
                      <option value="">(散客)</option>
                      {members.map(m => (<option key={m.id} value={m.id}>{m.name}</option>))}
                    </select>

                    <div style={{display:'flex', gap:'5px'}}>
                        <button onClick={confirmCheckout} style={{...styles.btnPrimary, marginTop:0, padding:'8px'}}>結帳</button>
                        <button onClick={() => setEditingId(null)} style={{...styles.btnPrimary, background:'#ccc', marginTop:0, padding:'8px'}}>取消</button>
                    </div>
                  </div>
                ) : (
                  // === 顯示模式 ===
                  <>
                    <div style={{fontSize:'13px', opacity:0.8}}>{item.task || '尚未指定'}</div>
                    <div style={{fontSize:'12px', color:'#6E824A', marginTop:'2px', fontWeight:'bold'}}>
                      {item.isPaid ? `$${item.price.toLocaleString()}` : '未結帳'}
                    </div>
                    {/* Google 日曆按鈕 (修正版) */}
                    {!item.isPaid && (
                      <button onClick={() => openGoogleCalendar(item)} style={{...styles.btnOutline, marginTop:'8px'}}>
                        <CalendarIcon size={12}/> 加入行事曆
                      </button>
                    )}
                  </>
                )}
              </div>
              <div style={{width: '60px', display:'flex', justifyContent:'flex-end', paddingTop:'2px'}}>
                {item.isPaid ? (
                   <div style={{textAlign:'right'}}>
                     <div style={{color:'#6E824A', display:'flex', alignItems:'center', fontSize:'12px', fontWeight:'bold', justifyContent:'flex-end'}}><CheckCircle size={16} style={{marginRight:2}}/> 已結</div>
                     <button onClick={() => handleUndo(item)} style={{fontSize:'10px', color:'#d9534f', background:'none', border:'none', textDecoration:'underline', cursor:'pointer', marginTop:'5px'}}>重置</button>
                   </div>
                ) : editingId !== item.id && (
                  <button onClick={() => startCheckout(item)} style={{background:'none', border:'1px solid #6E824A', color:'#6E824A', borderRadius:'20px', padding:'4px 8px', fontSize:'12px', cursor:'pointer'}}>結帳</button>
                )}
              </div>
            </div>
          </div>
        ))
      )}
    </div>
  );
};

// --- 子組件：庫存管理 (UI 優化版) ---
const SalesPage = ({ products = [], serviceRevenue = 0, productRevenue = 0, onAddProduct, onDeleteProduct }) => {
  const [tab, setTab] = useState('sales');
  const [isAdding, setIsAdding] = useState(false);
  const [pForm, setPForm] = useState({ name: '', cost: '', price: '', stock: '' });

  const handleAddSubmit = () => {
    if(!pForm.name || !pForm.price) return alert("請輸入名稱與售價");
    onAddProduct({ ...pForm, id: Date.now(), cost: parseInt(pForm.cost)||0, price: parseInt(pForm.price), stock: parseInt(pForm.stock)||0 });
    setIsAdding(false);
    setPForm({ name: '', cost: '', price: '', stock: '' });
  };

  return (
    <div style={{paddingTop: '20px'}}>
      <div style={{display:'flex', margin:'0 20px 15px', borderBottom:'1px solid #ddd'}}>
        <div style={{...styles.tabBtnBase, ...(tab === 'sales' ? styles.tabBtnActive : {})}} onClick={() => setTab('sales')}>業績總覽</div>
        <div style={{...styles.tabBtnBase, ...(tab === 'inventory' ? styles.tabBtnActive : {})}} onClick={() => setTab('inventory')}>庫存管理</div>
      </div>

      {tab === 'sales' ? (
        <>
          <div style={{...styles.card, background:'rgba(219, 196, 165, 0.2)', textAlign:'center', border:'none'}}>
             <div style={{fontSize:'12px', opacity:0.8}}>今日總營收</div>
             <div style={{fontSize:'28px', fontWeight:'bold', color:'#6E824A', margin:'5px 0'}}>${(serviceRevenue + productRevenue).toLocaleString()}</div>
          </div>
          <div style={{padding: '0 20px'}}>
            <div style={styles.card}>
              <div style={{display:'flex', justifyContent:'space-between', marginBottom:'12px', borderBottom:'1px dashed #ddd', paddingBottom:'8px'}}>
                <span>💇‍♀️ 服務收入</span><span style={{fontWeight:'bold'}}>${serviceRevenue.toLocaleString()}</span>
              </div>
              <div style={{display:'flex', justifyContent:'space-between'}}>
                <span>🧴 產品銷售</span><span style={{fontWeight:'bold'}}>${productRevenue.toLocaleString()}</span>
              </div>
            </div>
          </div>
        </>
      ) : (
        <div style={{paddingBottom:'20px'}}>
          <div style={{padding:'0 20px 10px', display:'flex', justifyContent:'space-between', alignItems:'center'}}>
             <h3 style={{fontSize:'16px', fontWeight:'bold'}}>商品列表</h3>
             <button onClick={() => setIsAdding(!isAdding)} style={{fontSize:'12px', background:'#6E824A', color:'white', padding:'6px 15px', borderRadius:'15px', border:'none', display:'flex', alignItems:'center', gap:'5px'}}><Plus size={14}/> {isAdding ? '取消' : '新增'}</button>
          </div>
          
          {/* UI 優化：欄位間距加大 (gap: 20px) */}
          {isAdding && (
            <div style={{...styles.card, background:'#fff', border:'2px solid #6E824A', padding:'20px'}}>
              <h4 style={{marginBottom:'15px', fontWeight:'bold', color:'#6E824A', fontSize:'16px'}}>新增商品</h4>
              <div style={{marginBottom:'15px'}}>
                <label style={styles.label}>商品名稱</label>
                <input style={styles.input} placeholder="例如：洗髮精" value={pForm.name} onChange={e=>setPForm({...pForm, name:e.target.value})} />
              </div>
              <div style={{display:'grid', gridTemplateColumns:'1fr 1fr 1fr', gap:'20px'}}>
                <div><label style={styles.label}>成本</label><input style={{...styles.input, marginBottom:0}} type="number" placeholder="0" value={pForm.cost} onChange={e=>setPForm({...pForm, cost:e.target.value})} /></div>
                <div><label style={styles.label}>售價</label><input style={{...styles.input, marginBottom:0}} type="number" placeholder="0" value={pForm.price} onChange={e=>setPForm({...pForm, price:e.target.value})} /></div>
                <div><label style={styles.label}>庫存</label><input style={{...styles.input, marginBottom:0}} type="number" placeholder="0" value={pForm.stock} onChange={e=>setPForm({...pForm, stock:e.target.value})} /></div>
              </div>
              <button style={styles.btnPrimary} onClick={handleAddSubmit}>確認新增</button>
            </div>
          )}

          {products.map(p => (
            <div key={p.id} style={styles.card}>
              <div style={{display:'flex', justifyContent:'space-between', alignItems:'center'}}>
                <div>
                  <div style={{fontWeight:'bold', fontSize:'16px'}}>{p.name}</div>
                  <div style={{fontSize:'12px', color:'#888', marginTop:'4px'}}>成本 ${p.cost} | 售價 ${p.price}</div>
                </div>
                <div style={{textAlign:'right'}}>
                  <div style={{fontSize:'20px', fontWeight:'bold', color:'#8A5E3F'}}>庫存: {p.stock}</div>
                  <div style={{fontSize:'10px', color:'#999'}}>單品利潤 ${p.price - p.cost}</div>
                </div>
              </div>
              <div style={{marginTop:'10px', paddingTop:'10px', borderTop:'1px solid #eee', display:'flex', justifyContent:'flex-end'}}>
                <button onClick={() => onDeleteProduct(p.id)} style={{color:'#999', background:'none', border:'none', fontSize:'12px', display:'flex', alignItems:'center', gap:'2px'}}><Trash2 size={12}/> 刪除</button>
              </div>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

// --- 子組件：會員頁面 ---
const MemberPage = ({ members, onAddMember, onUpdatePoints }) => {
  const [view, setView] = useState('list');
  const [currentMember, setCurrentMember] = useState(null);
  const [form, setForm] = useState({ name: '', phone: '', email: '' });
  const [amount, setAmount] = useState('');
  const [adjustPts, setAdjustPts] = useState('');

  const handleAddSubmit = () => {
    if(!form.name) return alert("請輸入姓名");
    onAddMember({ ...form, id: Date.now(), points: 0, totalSpend: 0 });
    setForm({name:'', phone:'', email:''});
    setView('list'); 
  };

  const handleManualAdjust = () => {
    if(!adjustPts) return;
    onUpdatePoints(currentMember.id, parseInt(adjustPts), 0);
    setAdjustPts('');
    alert("點數調整完成");
  };

  const calculatePoints = () => {
    if(!amount) return;
    const pts = Math.floor(parseInt(amount)/50);
    onUpdatePoints(currentMember.id, pts, parseInt(amount));
    setAmount('');
    alert(`消費登記完成！獲得 ${pts} 點`);
  };

  return (
    <div style={{paddingTop: '20px'}}>
      {view === 'list' && (
        <div style={{padding:'0 20px'}}>
          <div style={{display:'flex', justifyContent:'space-between', alignItems:'center', marginBottom:'15px'}}>
            <h2 style={{fontSize:'20px', fontWeight:'bold'}}>會員列表</h2>
            <button onClick={() => setView('add')} style={{background:'#6E824A', color:'white', border:'none', borderRadius:'20px', padding:'5px 12px', fontSize:'12px', display:'flex', alignItems:'center', gap:'4px'}}><Plus size={14}/> 新增</button>
          </div>
          {members.map(m => (
            <div key={m.id} onClick={() => { setCurrentMember(m); setView('detail'); }} style={{...styles.card, cursor:'pointer', display:'flex', justifyContent:'space-between', alignItems:'center'}}>
               <div><div style={{fontWeight:'bold'}}>{m.name}</div><div style={{fontSize:'12px', color:'#888'}}>{m.phone}</div></div>
               <div style={{color:'#6E824A', fontWeight:'bold'}}>{m.points} pt <ChevronRight size={16}/></div>
            </div>
          ))}
        </div>
      )}

      {view === 'add' && (
        <div style={{padding:'0 20px'}}>
          <button onClick={() => setView('list')} style={{background:'none', border:'none', marginBottom:'10px', display:'flex', alignItems:'center', gap:'5px', color:'#8A5E3F', cursor:'pointer'}}><ArrowLeft size={20}/> 返回列表</button>
          <div style={styles.card}>
            <label style={styles.label}>姓名 (必填)</label><input style={styles.input} placeholder="姓名" value={form.name} onChange={e=>setForm({...form, name:e.target.value})} />
            <label style={styles.label}>電話</label><input style={styles.input} placeholder="電話" value={form.phone} onChange={e=>setForm({...form, phone:e.target.value})} />
            <label style={styles.label}>Email</label><input style={styles.input} placeholder="Email" value={form.email} onChange={e=>setForm({...form, email:e.target.value})} />
            <button style={styles.btnPrimary} onClick={handleAddSubmit}>確認新增</button>
          </div>
        </div>
      )}

      {view === 'detail' && currentMember && (
        <div style={{padding:'0 20px'}}>
          <button onClick={() => setView('list')} style={{background:'none', border:'none', marginBottom:'10px', display:'flex', alignItems:'center', gap:'5px', color:'#8A5E3F', cursor:'pointer'}}><ArrowLeft size={20}/> 返回列表</button>
          <div style={{...styles.card, background:'linear-gradient(135deg, #8A5E3F, #6E824A)', color:'#EBE7E0'}}>
            <div style={{fontSize:'22px', fontWeight:'bold'}}>{currentMember.name}</div>
            <div style={{fontSize:'12px', opacity:0.8}}>{currentMember.email}</div>
            <div style={{marginTop:'20px', display:'flex', justifyContent:'space-between', alignItems:'flex-end'}}>
              <div><span style={{fontSize:'28px', fontWeight:'bold'}}>{currentMember.points}</span> pt</div>
              <div style={{fontSize:'12px'}}>總消費 ${currentMember.totalSpend}</div>
            </div>
          </div>
          <div style={{marginTop:'20px'}}>
             <h3 style={{fontSize:'14px', fontWeight:'bold', marginBottom:'5px'}}>消費累積 (每$50=1點)</h3>
             <div style={{display:'flex', gap:'10px'}}>
               <input style={{...styles.input, marginBottom:0}} type="number" placeholder="消費金額" value={amount} onChange={e=>setAmount(e.target.value)} />
               <button onClick={calculatePoints} style={{background:'#6E824A', color:'white', border:'none', borderRadius:'6px', padding:'0 15px'}}>確認</button>
             </div>
          </div>
          <div style={{marginTop:'20px', paddingTop:'20px', borderTop:'1px dashed #ccc'}}>
             <h3 style={{fontSize:'14px', fontWeight:'bold', marginBottom:'5px', color:'#d9534f'}}>手動調整點數 (補發/扣除)</h3>
             <div style={{display:'flex', gap:'10px'}}>
               <input style={{...styles.input, marginBottom:0}} type="number" placeholder="+/- 點數" value={adjustPts} onChange={e=>setAdjustPts(e.target.value)} />
               <button onClick={handleManualAdjust} style={{background:'#d9534f', color:'white', border:'none', borderRadius:'6px', padding:'0 15px'}}>調整</button>
             </div>
          </div>
        </div>
      )}
    </div>
  );
};

// --- 子組件：作品集頁面 ---
const PortfolioPage = ({ photos, onAddPhoto, onDeletePhoto, onEditPhoto }) => {
  const [editingId, setEditingId] = useState(null);
  const [editTitle, setEditTitle] = useState('');
  const [editDesc, setEditDesc] = useState('');

  const handleFileChange = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => { onAddPhoto({ id: Date.now(), img: reader.result, title: '新作品', desc: '' }); };
      reader.readAsDataURL(file);
    }
  };

  const startEdit = (p) => { setEditingId(p.id); setEditTitle(p.title); setEditDesc(p.desc || ''); };
  const saveEdit = (id) => { onEditPhoto(id, editTitle, editDesc); setEditingId(null); };

  return (
    <div style={{padding:'20px'}}>
      <div style={{display:'flex', justifyContent:'space-between', alignItems:'center', marginBottom:'15px'}}>
         <h2 style={{fontSize:'20px', fontWeight:'bold'}}>Portfolio</h2>
         <label style={{background:'#6E824A', color:'white', padding:'6px 12px', borderRadius:'20px', fontSize:'12px', display:'flex', alignItems:'center', gap:'4px', cursor:'pointer'}}>
            <Camera size={16}/> 新增照片
            <input type="file" accept="image/*" style={{display:'none'}} onChange={handleFileChange} />
         </label>
      </div>
      <div style={{display:'grid', gridTemplateColumns:'1fr', gap:'20px'}}> 
         {photos.map(p => (
           <div key={p.id} style={{background:'white', borderRadius:'12px', overflow:'hidden', boxShadow:'0 2px 5px rgba(0,0,0,0.1)'}}>
              <div style={{position:'relative', aspectRatio:'1/1'}}>
                <img src={p.img} alt={p.title} style={{width:'100%', height:'100%', objectFit:'cover'}} />
                {editingId !== p.id && (
                  <div style={{position:'absolute', top:5, right:5, display:'flex', gap:'5px'}}>
                    <button onClick={() => startEdit(p)} style={{background:'rgba(255,255,255,0.9)', border:'none', borderRadius:'50%', width:'30px', height:'30px', display:'flex', alignItems:'center', justifyContent:'center'}}><Edit2 size={14}/></button>
                    <button onClick={() => onDeletePhoto(p.id)} style={{background:'rgba(255,255,255,0.9)', border:'none', borderRadius:'50%', width:'30px', height:'30px', display:'flex', alignItems:'center', justifyContent:'center', color:'#d9534f'}}><Trash2 size={14}/></button>
                  </div>
                )}
              </div>
              <div style={{padding:'12px'}}>
                 {editingId === p.id ? (
                   <div style={{display:'flex', flexDirection:'column', gap:'8px'}}>