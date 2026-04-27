# EmployeeDashboard
EmployeeDashboard
import React, { useState, useEffect } from 'react';

function EmployeeDashboard({ user }) {
  // Inventory state
  const [products, setProducts] = useState([]);
  const [showProductForm, setShowProductForm] = useState(false);
  const [editingProduct, setEditingProduct] = useState(null);
  const [productForm, setProductForm] = useState({
    name: '',
    quantity: '',
    unit: 'لتر',
    price: ''
  });

  // Priority state
  const [priorities, setPriorities] = useState([
    { id: 1, name: 'حالات الطوارئ والإسعاف', order: 1, key: 'emergency' },
    { id: 2, name: 'الحماية المدنية', order: 2, key: 'civilProtection' },
    { id: 3, name: 'المؤسسات', order: 3, key: 'institutions' },
    { id: 4, name: 'الأفراد', order: 4, key: 'individuals' }
  ]);

  // Load data from localStorage
  useEffect(() => {
    // Load products
    const storedProducts = localStorage.getItem('fuelStationProducts');
    if (storedProducts) {
      setProducts(JSON.parse(storedProducts));
    } else {
      // Default products
      const defaultProducts = [
        { id: 1, name: 'بنزين عادي', quantity: 5000, unit: 'لتر', price: 45 },
        { id: 2, name: 'بنزين ممتاز', quantity: 3000, unit: 'لتر', price: 50 },
        { id: 3, name: 'مازوت', quantity: 8000, unit: 'لتر', price: 40 },
        { id: 4, name: 'زيت محرك 10W40', quantity: 100, unit: 'قطعة', price: 1200 },
        { id: 5, name: 'زيت محرك 20W50', quantity: 80, unit: 'قطعة', price: 1100 }
      ];
      setProducts(defaultProducts);
      localStorage.setItem('fuelStationProducts', JSON.stringify(defaultProducts));
    }

    // Load priority order (if saved)
    const storedPriorities = localStorage.getItem('fuelStationPriorities');
    if (storedPriorities) {
      setPriorities(JSON.parse(storedPriorities));
    } else {
      localStorage.setItem('fuelStationPriorities', JSON.stringify(priorities));
    }
  }, []);

  // Save products whenever they change
  useEffect(() => {
    localStorage.setItem('fuelStationProducts', JSON.stringify(products));
  }, [products]);

  // Save priorities whenever they change
  useEffect(() => {
    localStorage.setItem('fuelStationPriorities', JSON.stringify(priorities));
  }, [priorities]);

  // Product form handlers
  const handleProductInput = (e) => {
    setProductForm({ ...productForm, [e.target.name]: e.target.value });
  };

  const addOrUpdateProduct = (e) => {
    e.preventDefault();
    if (!productForm.name || !productForm.quantity) {
      alert('يرجى إدخال اسم المنتج والكمية');
      return;
    }

    if (editingProduct) {
      // Update existing product
      setProducts(products.map(p => 
        p.id === editingProduct.id 
          ? { ...p, ...productForm, quantity: parseInt(productForm.quantity), price: parseFloat(productForm.price) }
          : p
      ));
      alert('تم تعديل المنتج بنجاح');
    } else {
      // Add new product
      const newId = products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1;
      const newProduct = {
        id: newId,
        ...productForm,
        quantity: parseInt(productForm.quantity),
        price: parseFloat(productForm.price)
      };
      setProducts([...products, newProduct]);
      alert('تم إضافة المنتج بنجاح');
    }
    resetProductForm();
  };

  const editProduct = (product) => {
    setEditingProduct(product);
    setProductForm({
      name: product.name,
      quantity: product.quantity,
      unit: product.unit,
      price: product.price
    });
    setShowProductForm(true);
  };

  const deleteProduct = (id) => {
    if (window.confirm('هل أنت متأكد من حذف هذا المنتج؟')) {
      setProducts(products.filter(p => p.id !== id));
      alert('تم حذف المنتج');
    }
  };

  const resetProductForm = () => {
    setProductForm({ name: '', quantity: '', unit: 'لتر', price: '' });
    setEditingProduct(null);
    setShowProductForm(false);
  };

  // Priority handlers
  const movePriorityUp = (index) => {
    if (index === 0) return;
    const newPriorities = [...priorities];
    [newPriorities[index - 1], newPriorities[index]] = [newPriorities[index], newPriorities[index - 1]];
    setPriorities(newPriorities);
  };

  const movePriorityDown = (index) => {
    if (index === priorities.length - 1) return;
    const newPriorities = [...priorities];
    [newPriorities[index + 1], newPriorities[index]] = [newPriorities[index], newPriorities[index + 1]];
    setPriorities(newPriorities);
  };

  return (
    <div className="dashboard employee-dashboard">
      <h2>لوحة تحكم الموظف</h2>
      
      {/* Employee Info Card */}
      <div className="employee-info-card">
        <h3>👋 مرحباً {user.name} {user.surname || ''}</h3>
        <div className="info-row">
          <span className="info-label">⏰ وقت العمل:</span>
          <span className="info-value">{user.workHours || 'غير محدد'}</span>
        </div>
        <div className="info-row">
          <span className="info-label">📋 المهام والدور:</span>
          <span className="info-value">{user.tasks || 'لا توجد مهام محددة'}</span>
        </div>
      </div>

      {/* Inventory Management Section */}
      <div className="admin-section">
        <div className="section-header">
          <h3>📦 إدارة المخزون</h3>
          <button className="btn-add" onClick={() => { resetProductForm(); setShowProductForm(!showProductForm); }}>
            {showProductForm ? 'إلغاء' : '+ إضافة منتج جديد'}
          </button>
        </div>

        {showProductForm && (
          <form className="product-form" onSubmit={addOrUpdateProduct}>
            <div className="form-row">
              <input type="text" name="name" placeholder="اسم المنتج" value={productForm.name} onChange={handleProductInput} required />
              <input type="number" name="quantity" placeholder="الكمية" value={productForm.quantity} onChange={handleProductInput} required />
            </div>
            <div className="form-row">
              <select name="unit" value={productForm.unit} onChange={handleProductInput}>
                <option value="لتر">لتر</option>
                <option value="قطعة">قطعة</option>
                <option value="كيلوغرام">كيلوغرام</option>
              </select>
              <input type="number" name="price" placeholder="السعر (دج)" value={productForm.price} onChange={handleProductInput} step="0.01" />
            </div>
            <div className="form-row">
              <button type="submit" className="btn-submit">{editingProduct ? 'تعديل' : 'إضافة'}</button>
              <button type="button" className="btn-cancel" onClick={resetProductForm}>إلغاء</button>
            </div>
          </form>
        )}

        <div className="product-list">
          <table className="data-table">
            <thead>
              <tr>
                <th>المنتج</th>
                <th>الكمية</th>
                <th>الوحدة</th>
                <th>السعر (دج)</th>
                <th>إجراءات</th>
              </tr>
            </thead>
            <tbody>
              {products.map(product => (
                <tr key={product.id}>
                  <td>{product.name}</td>
                  <td className={product.quantity < 100 ? 'low-stock' : ''}>{product.quantity}</td>
                  <td>{product.unit}</td>
                  <td>{product.price}</td>
                  <td>
                    <button className="btn-edit" onClick={() => editProduct(product)}>تعديل</button>
                    <button className="btn-delete" onClick={() => deleteProduct(product.id)}>حذف</button>
                  </td>
                </tr>
              ))}
              {products.length === 0 && (
                <tr><td colSpan="5" style={{textAlign:'center'}}>لا توجد منتجات</td></tr>
              )}
            </tbody>
          </table>
        </div>
      </div>

      {/* Priority Management Section */}
      <div className="admin-section">
        <div className="section-header">
          <h3>🔢 إدارة الأولويات</h3>
          <p className="info-text">ترتيب الأولوية للخدمة (الأعلى أولاً)</p>
        </div>
        <div className="priority-list">
          {priorities.map((priority, index) => (
            <div key={priority.id} className="priority-item">
              <div className="priority-rank">{index + 1}</div>
              <div className="priority-name">{priority.name}</div>
              <div className="priority-actions">
                {index > 0 && <button onClick={() => movePriorityUp(index)} className="move-up">▲</button>}
                {index < priorities.length - 1 && <button onClick={() => movePriorityDown(index)} className="move-down">▼</button>}
              </div>
            </div>
          ))}
        </div>
        <div className="priority-note">
          <small>* يتم تطبيق هذا الترتيب عند تنظيم الطوابير وتقديم الخدمة</small>
        </div>
      </div>
    </div>
  );
}

export default EmployeeDashboard;
