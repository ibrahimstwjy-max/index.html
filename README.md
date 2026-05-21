import React, { useState, useEffect, useRef } from 'react';
import { 
  LayoutDashboard, 
  UploadCloud, 
  RotateCcw, 
  Calendar, 
  CalendarOff, 
  ShieldCheck, 
  Package, 
  TrendingUp, 
  Banknote, 
  Award, 
  Users, 
  Search, 
  Crown, 
  Eye, 
  X, 
  ExternalLink,
  PackageCheck,
  Coins,
  Frown
} from 'lucide-react';

export default function App() {
  // --- STATE DASHBOARD ---
  const [activeTab, setActiveTab] = useState('dashboard');
  const [originalData, setOriginalData] = useState([]);
  const [filteredData, setFilteredData] = useState([]);
  const [dataStatus, setDataStatus] = useState('Menggunakan Data Simulasi');
  const [isDataLoaded, setIsDataLoaded] = useState(false);

  // Filter States
  const [filterSku, setFilterSku] = useState('ALL');
  const [filterKaryawan, setFilterKaryawan] = useState('ALL');
  const [filterStatus, setFilterStatus] = useState('ALL');
  const [searchQuery, setSearchQuery] = useState('');
  const [cutoffStart, setCutoffStart] = useState('');
  const [cutoffEnd, setCutoffEnd] = useState('');
  const [timePreset, setTimePreset] = useState('all');
  const [currentTrendView, setCurrentTrendView] = useState('both');

  // Dropdown Options
  const [skuOptions, setSkuOptions] = useState([]);
  const [karyawanOptions, setKaryawanOptions] = useState([]);

  // Modal State
  const [selectedEmployee, setSelectedEmployee] = useState(null);
  const [isModalOpen, setIsModalOpen] = useState(false);

  // Chart Refs & Libraries Loaded State
  const [librariesLoaded, setLibrariesLoaded] = useState(false);
  const trendChartRef = useRef(null);
  const skuChartRef = useRef(null);
  const miniChartRef = useRef(null);
  const trendCanvasRef = useRef(null);
  const skuCanvasRef = useRef(null);
  const miniCanvasRef = useRef(null);

  // --- DATA MASTER STATUS KARYAWAN ---
  const [employeesStatus, setEmployeesStatus] = useState({
    'ANDIN HANIFAH': { status: 'Inactive', joinDate: '2026-02-10', exitDate: '2026-02-11' },
    'NATASYA DWI HANDAYANI': { status: 'Inactive', joinDate: '2026-02-11', exitDate: '2026-02-12' },
    'JIHAN ROJWAA ZAAHIRO': { status: 'Active', joinDate: '2026-02-10', exitDate: null },
    'LISA ANGGRAINI': { status: 'Active', joinDate: '2026-02-10', exitDate: null },
    'NADIYA HASNAH PUTRI': { status: 'Inactive', joinDate: '2026-02-10', exitDate: '2026-02-11' },
    'PRITA LAURA SHINTIA BELLA': { status: 'Inactive', joinDate: '2026-02-10', exitDate: '2026-02-11' },
    'VANDA NUR MASHUDA': { status: 'Inactive', joinDate: '2026-02-10', exitDate: '2026-02-11' },
    'MAY DWI INDAHSARI': { status: 'Active', joinDate: '2026-02-12', exitDate: null },
    'SITI KHOTIJAH': { status: 'Inactive', joinDate: '2026-02-12', exitDate: '2026-04-10' },
    'YULIAN EKA MALDINI': { status: 'Inactive', joinDate: '2026-02-12', exitDate: '2026-04-16' },
    'AISAH YULIA FANI': { status: 'Inactive', joinDate: '2026-02-13', exitDate: '2026-02-25' },
    'CELLYNA OCTAVIA': { status: 'Inactive', joinDate: '2026-02-13', exitDate: '2026-03-12' },
    'FAUZI FAHMI ROSYADI': { status: 'Inactive', joinDate: '2026-02-13', exitDate: '2026-03-27' },
    'VIKING FATKHUR ROSA': { status: 'Active', joinDate: '2026-03-07', exitDate: null },
    "ACHMAD FUADI AS'AD": { status: 'Active', joinDate: '2026-03-09', exitDate: null },
    'CATRA ALBIAN NARTA': { status: 'Inactive', joinDate: '2026-03-09', exitDate: '2026-03-11' },
    'FITRIA ANITA': { status: 'Active', joinDate: '2026-03-09', exitDate: null },
    'JOKO PAMUJI': { status: 'Active', joinDate: '2026-03-09', exitDate: null },
    'RADITYA RIZKI PRATAMA': { status: 'Inactive', joinDate: '2026-03-09', exitDate: '2026-03-10' },
    'RINI WAHYU WIDIA A.': { status: 'Inactive', joinDate: '2026-03-09', exitDate: '2026-03-10' },
    'YUSRIL MAHAYAKSA': { status: 'Active', joinDate: '2026-03-09', exitDate: null },
    'YUSUF PRASETYO': { status: 'Active', joinDate: '2026-03-09', exitDate: null },
    'AZZAHRA DWI SAGITA PUTRI NUGROHO': { status: 'Active', joinDate: '2026-03-11', exitDate: null },
    'EMA ERPIANAH': { status: 'Inactive', joinDate: '2026-03-11', exitDate: '2026-03-14' },
    'SITI KRISTINAH': { status: 'Inactive', joinDate: '2026-03-11', exitDate: '2026-03-14' },
    'WAHDANIA IQLIMA ADAMIA': { status: 'Inactive', joinDate: '2026-03-11', exitDate: '2026-03-11' },
    'YESI RISKA MEILENI': { status: 'Active', joinDate: '2026-03-11', exitDate: null },
    'NAJWA AULIA': { status: 'Active', joinDate: '2026-03-11', exitDate: null }
  });

  // --- MOCK DATA AWAL ---
  const mockDataHasil = [
    { Tanggal: '2026-02-10', Karyawan: 'ANDIN HANIFAH', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 0, Upah: 0, TargetQty: 350, TargetRp: 215000, Achievement: 0 },
    { Tanggal: '2026-02-10', Karyawan: 'JIHAN ROJWAA ZAAHIRO', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 360, Upah: 230000, TargetQty: 350, TargetRp: 215000, Achievement: 102 },
    { Tanggal: '2026-02-10', Karyawan: 'LISA ANGGRAINI', SKU: '005 MIGI2 WAFER COKLAT (16x10)', Qty: 390, Upah: 245000, TargetQty: 400, TargetRp: 250000, Achievement: 97 },
    { Tanggal: '2026-02-10', Karyawan: 'NADIYA HASNAH PUTRI', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 310, Upah: 215000, TargetQty: 350, TargetRp: 215000, Achievement: 88 },
    { Tanggal: '2026-02-10', Karyawan: 'PRITA LAURA SHINTIA BELLA', SKU: '005 MIGI2 WAFER COKLAT (16x10)', Qty: 410, Upah: 255000, TargetQty: 400, TargetRp: 250000, Achievement: 102 },
    { Tanggal: '2026-02-10', Karyawan: 'VANDA NUR MASHUDA', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 0, Upah: 0, TargetQty: 350, TargetRp: 215000, Achievement: 0 },
    { Tanggal: '2026-02-11', Karyawan: 'NATASYA DWI HANDAYANI', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 310, Upah: 215000, TargetQty: 350, TargetRp: 215000, Achievement: 88 },
    { Tanggal: '2026-02-11', Karyawan: 'JIHAN ROJWAA ZAAHIRO', SKU: '005 YALE ST2BLT COKLAT (16x10)', Qty: 360, Upah: 230000, TargetQty: 350, TargetRp: 215000, Achievement: 102 },
    { Tanggal: '2026-02-11', Karyawan: 'LISA ANGGRAINI', SKU: '005 MIGI2 WAFER COKLAT (16x10)', Qty: 390, Upah: 245000, TargetQty: 400, TargetRp: 250000, Achievement: 97 },
    { Tanggal: '2026-02-11', Karyawan: 'MAY DWI INDAHSARI', SKU: '005 MIGI2 WAFER COKLAT (16x10)', Qty: 410, Upah: 255000, TargetQty: 400, TargetRp: 250000, Achievement: 102 },
    { Tanggal: '2026-02-12', Karyawan: 'SITI KHOTIJAH', SKU: '005 MOMOGI STICK JG BAKAR (8 IN)', Qty: 150, Upah: 110000, TargetQty: 150, TargetRp: 110000, Achievement: 100 },
    { Tanggal: '2026-02-12', Karyawan: 'YULIAN EKA MALDINI', SKU: '005 MOMOGI STICK JG BAKAR (8 IN)', Qty: 130, Upah: 95000, TargetQty: 150, TargetRp: 110000, Achievement: 86.6 },
    { Tanggal: '2026-02-12', Karyawan: 'ANDIN HANIFAH', SKU: '005 MOMOGI STICK JG BAKAR (8 IN)', Qty: 160, Upah: 120000, TargetQty: 150, TargetRp: 110000, Achievement: 106 },
    { Tanggal: '2026-02-13', Karyawan: 'MAY DWI INDAHSARI', SKU: '005 MIGI2 WAFER COKLAT (16x10)', Qty: 420, Upah: 260000, TargetQty: 400, TargetRp: 250000, Achievement: 105 }
  ];

  // --- MEMUAT SCRIPT DAN PERPUSTAKAAN SECARA DINAMIS ---
  useEffect(() => {
    const loadScript = (url) => {
      return new Promise((resolve, reject) => {
        if (document.querySelector(`script[src="${url}"]`)) {
          resolve();
          return;
        }
        const script = document.createElement('script');
        script.src = url;
        script.async = true;
        script.onload = () => resolve();
        script.onerror = () => reject();
        document.head.appendChild(script);
      });
    };

    Promise.all([
      loadScript('https://cdn.jsdelivr.net/npm/chart.js'),
      loadScript('https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.3.2/papaparse.min.js'),
      loadScript('https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js')
    ])
      .then(() => {
        setLibrariesLoaded(true);
        // Load data simulasi awal setelah librari siap
        loadInitialData(mockDataHasil);
      })
      .catch((err) => console.error("Gagal memuat pustaka pendukung", err));
  }, []);

  // --- INISIALISASI DATA ---
  const loadInitialData = (rawArray) => {
    setOriginalData(rawArray);
    if (rawArray.length > 0) {
      const validDates = rawArray
        .map(d => d.Tanggal)
        .filter(Boolean)
        .sort();
      if (validDates.length > 0) {
        setCutoffStart(validDates[0]);
        setCutoffEnd(validDates[validDates.length - 1]);
      }
    }
  };

  // --- EXTRACT OPTIONS FILTER ---
  useEffect(() => {
    if (originalData.length === 0) return;
    const skus = [...new Set(originalData.map(d => d.SKU))].sort();
    const karyawans = [...new Set(originalData.map(d => d.Karyawan))].sort();
    setSkuOptions(skus);
    setKaryawanOptions(karyawans);
  }, [originalData]);

  // --- PROSES DAN FILTER DATA UTAMA ---
  useEffect(() => {
    if (originalData.length === 0) return;

    const filtered = originalData.filter(d => {
      // Saringan validasi kolom target wajib diisi dan di atas 0
      if (!d.TargetQty || d.TargetQty <= 0 || !d.TargetRp || d.TargetRp <= 0) {
        return false;
      }
      if (!d.Karyawan || d.Karyawan === 'Karyawan Tanpa Nama') return false;

      // Filter tambahan pencegahan agar SKU non-target tidak lolos ke UI
      const skuLower = (d.SKU || '').toLowerCase();
      const isExplicitExcluded = skuLower.includes('sealing') || 
                                 skuLower.includes('stempel') || 
                                 skuLower.includes('sortir') || 
                                 skuLower.includes('pellet');
      if (isExplicitExcluded) return false;

      const empData = employeesStatus[d.Karyawan.toUpperCase()];
      const empStatus = empData ? empData.status : 'Active';

      const matchSku = (filterSku === 'ALL' || d.SKU === filterSku);
      const matchKaryawan = (filterKaryawan === 'ALL' || d.Karyawan === filterKaryawan);
      const matchStatus = (filterStatus === 'ALL' || empStatus === filterStatus); 
      const matchSearch = (!searchQuery || d.Karyawan.toLowerCase().includes(searchQuery.toLowerCase()));
      
      let matchDate = true;
      if (d.Tanggal) {
        if (cutoffStart && cutoffStart > d.Tanggal) matchDate = false;
        if (cutoffEnd && d.Tanggal > cutoffEnd) matchDate = false;
      }

      return matchSku && matchKaryawan && matchStatus && matchSearch && matchDate;
    });

    setFilteredData(filtered);
  }, [originalData, filterSku, filterKaryawan, filterStatus, searchQuery, cutoffStart, cutoffEnd, employeesStatus]);

  // --- RENDER SEMUA GRAFIK SAAT DATA FILTER BERUBAH ---
  useEffect(() => {
    if (!librariesLoaded || filteredData.length === 0 || activeTab !== 'dashboard') return;

    // 1. Rata-Rata Produktivitas 3 Bulan Terakhir (Mini Chart)
    renderMini3MonthChart();

    // 2. Tren % Rerata Pencapaian Harian (Trend Chart)
    renderTrendLineChart();

    // 3. Top SKU Berdasarkan Produktivitas (SKU Chart)
    renderTopSkuBarChart();

    // Cleanup saat unmount atau render ulang
    return () => {
      if (miniChartRef.current) miniChartRef.current.destroy();
      if (trendChartRef.current) trendChartRef.current.destroy();
      if (skuChartRef.current) skuChartRef.current.destroy();
    };
  }, [filteredData, currentTrendView, librariesLoaded, activeTab]);

  // --- FUNGSI PARSING UNTUK EXCEL / CSV ---
  const normalizeDate = (dateStr) => {
    if (dateStr === null || dateStr === undefined) return "";
    
    if (dateStr instanceof Date) {
      if (!isNaN(dateStr.getTime())) {
        const y = dateStr.getFullYear();
        const m = String(dateStr.getMonth() + 1).padStart(2, '0');
        const d = String(dateStr.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }
    }
    
    if (typeof dateStr === 'number') {
      const date_info = new Date(Math.round((dateStr - 25569) * 86400 * 1000));
      if (!isNaN(date_info.getTime())) {
        const offsetMs = date_info.getTimezoneOffset() * 60000;
        const localDate = new Date(date_info.getTime() + offsetMs);
        const y = localDate.getFullYear();
        const m = String(localDate.getMonth() + 1).padStart(2, '0');
        const d = String(localDate.getDate()).padStart(2, '0');
        return `${y}-${m}-${d}`;
      }
    }
    
    let str = String(dateStr).trim();
    if (!str) return "";
    
    if (str.includes(" ")) {
      str = str.split(" ")[0];
    }
    
    if (/^\d{4}-\d{2}-\d{2}$/.test(str)) {
      return str;
    }
    
    const months = {
      jan: "01", feb: "02", mar: "03", apr: "04", mei: "05", may: "05", jun: "06",
      jul: "07", ags: "08", aug: "08", sep: "09", okt: "10", oct: "10", nov: "11", des: "12", dec: "12"
    };
    
    const parts = str.split('-');
    if (parts.length === 3) {
      const day = parts[0].padStart(2, '0');
      const monthStr = parts[1].toLowerCase().substring(0, 3);
      const month = months[monthStr] || "01";
      let year = parts[2];
      if (year.length === 2) {
        year = "20" + year;
      }
      return `${year}-${month}-${day}`;
    }
    
    const slashParts = str.split('/');
    if (slashParts.length === 3) {
      if (slashParts[0].length === 4) {
        return `${slashParts[0]}-${slashParts[1].padStart(2, '0')}-${slashParts[2].padStart(2, '0')}`;
      } else {
        return `${slashParts[2]}-${slashParts[1].padStart(2, '0')}-${slashParts[0].padStart(2, '0')}`;
      }
    }
    
    return str;
  };

  const parseIndonesianNumber = (val) => {
    if (val === null || val === undefined) return 0;
    if (typeof val === 'number') {
      return isNaN(val) ? 0 : val;
    }
    let str = String(val).trim();
    if (!str) return 0;
    
    let cleanStr = str.replace(/\./g, '');
    cleanStr = cleanStr.replace(/,/g, '.');
    const parsed = parseFloat(cleanStr);
    return isNaN(parsed) ? 0 : parsed;
  };

  const processParsedRawData = (parsedRows) => {
    if (parsedRows.length === 0) return;

    const firstRowKeys = Object.keys(parsedRows[0]);
    let hasTargetQtyColumn = false;
    let hasTargetRpColumn = false;
    let hasRateColumn = false;
    let hasAchColumn = false;

    firstRowKeys.forEach(key => {
      const keyLowerClean = key.toLowerCase().replace(/\s/g, '');
      if (keyLowerClean.indexOf('targetqty') !== -1) hasTargetQtyColumn = true;
      if (keyLowerClean.indexOf('targetrupiah') !== -1 || keyLowerClean.indexOf('targetrp') !== -1) hasTargetRpColumn = true;
      if (keyLowerClean.indexOf('rateupahborongan') !== -1 || keyLowerClean.indexOf('ratesku') !== -1 || keyLowerClean === 'rate') hasRateColumn = true;
      if (keyLowerClean.indexOf('achieve') !== -1) hasAchColumn = true;
    });

    const customParsedList = parsedRows.map(row => {
      const skuName = String(row['Nama SKU'] || row['SKU'] || 'SKU Standard').trim();
      const skuLower = skuName.toLowerCase();

      // Cek apakah SKU merupakan pekerjaan non-target / pendukung (Sealing, Stempel, Sortir, Pellet)
      const isExplicitExcluded = skuLower.includes('sealing') || 
                                 skuLower.includes('stempel') || 
                                 skuLower.includes('sortir') || 
                                 skuLower.includes('pellet');

      // Ambil nilai Target Qty & Rate mentah di berkas pengunggahan
      const rawTargetQty = row['Target Qty'] || row['TargetQty'] || '';
      const rawRate = row['Rate Upah Borongan'] || row['Rate SKU'] || row['Rate'] || '';

      const parsedTargetQty = rawTargetQty ? parseIndonesianNumber(rawTargetQty) : 0;
      const parsedRate = rawRate ? parseIndonesianNumber(rawRate) : 0;

      // Jika SKU diabaikan, ATAU tidak memiliki Target Qty asli, ATAU tidak memiliki Rate Upah asli yang valid:
      if (isExplicitExcluded || parsedTargetQty <= 0 || parsedRate <= 0) {
        return null; // Baris ini diabaikan total dari kalkulasi
      }

      const qty = parseIndonesianNumber(row['Jumlah Barang'] || row['Qty'] || 0);
      const rate = parsedRate;
      let upah = parseIndonesianNumber(row['Total Upah'] || row['Amount'] || row['Amount Rate'] || 0);
      
      if (isNaN(upah) || !(upah > 0)) {
        upah = qty * rate;
      }

      let targetQty = parsedTargetQty;
      let targetRp = parseIndonesianNumber(row['Target Rupiah'] || row['TargetRupiah'] || row['Target Rp'] || 0);
      if (isNaN(targetRp) || !(targetRp > 0)) {
        targetRp = targetQty * rate;
      }

      let achPercent = 0;
      if (hasAchColumn) {
        achPercent = parseIndonesianNumber(row['Achievemet (%)'] || row['Achievement (%)'] || row['Achievement Qty'] || 0);
      }
      if (isNaN(achPercent) || !(achPercent > 0)) {
        achPercent = targetQty > 0 ? (qty / targetQty) * 100 : 0;
      }
      
      return {
        Tanggal: normalizeDate(row['Tanggal'] || row['Date'] || row['TANGGAL'] || ""),
        Karyawan: (row['Nama Karyawan'] || row['Nama'] || 'Karyawan Tanpa Nama').trim(),
        SKU: skuName,
        Qty: qty,
        Upah: upah,
        TargetQty: targetQty,
        TargetRp: targetRp,
        Achievement: achPercent
      };
    }).filter(Boolean); // Hanya menyaring baris data yang valid & memiliki target capaian produktif

    setDataStatus('Menggunakan Data Berkas Pekerjaan Baru');
    setIsDataLoaded(true);
    loadInitialData(customParsedList);
  };

  const handleFileUpload = (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const fileExtension = file.name.split('.').pop().toLowerCase();
    const reader = new FileReader();

    if (fileExtension === 'xlsx' || fileExtension === 'xls') {
      reader.onload = (e) => {
        const data = new Uint8Array(e.target.result);
        const workbook = window.XLSX.read(data, { type: 'array', cellDates: false });
        const sheetNames = workbook.SheetNames;
        
        let evalSheetName = "";
        let masterSheetName = "";

        // Cari exact match
        sheetNames.forEach(sName => {
          const sNameLower = sName.trim().toLowerCase();
          if (sNameLower === "data hasil pemagangan smj") evalSheetName = sName;
          if (sNameLower === "nama karyawan magang smj" || sNameLower === "nama karyawan") masterSheetName = sName;
        });

        // Fallback parsial
        if (!evalSheetName) {
          evalSheetName = sheetNames.find(s => s.toLowerCase().indexOf("data hasil pemagangan") !== -1 && s.toLowerCase().indexOf("copy of") === -1) || "";
        }
        if (!evalSheetName) {
          evalSheetName = sheetNames.find(s => s.toLowerCase().indexOf("data hasil pemagangan") !== -1) || "";
        }
        if (!masterSheetName) {
          masterSheetName = sheetNames.find(s => s.toLowerCase().indexOf("nama karyawan") !== -1) || "";
        }

        if (evalSheetName || masterSheetName) {
          let updatedStatusCount = 0;
          
          if (masterSheetName) {
            const masterSheet = workbook.Sheets[masterSheetName];
            const parsedMaster = window.XLSX.utils.sheet_to_json(masterSheet, { defval: "" });
            const updatedStatus = { ...employeesStatus };
            
            parsedMaster.forEach(row => {
              const name = (row['Nama'] || row['Nama Karyawan'] || row['Karyawan'] || '').trim().toUpperCase();
              const status = (row['Status'] || 'Active').trim();
              const joinDate = normalizeDate(row['Join Date'] || row['Tanggal Masuk'] || row['Tanggal Join'] || '');
              const exitDate = normalizeDate(row['Exit Date'] || row['Tanggal Keluar'] || row['Tanggal Resign'] || '');
              if (name) {
                updatedStatus[name] = {
                  status: status,
                  joinDate: joinDate || "-",
                  exitDate: status === "Inactive" ? (exitDate || "-") : null
                };
                updatedStatusCount++;
              }
            });
            setEmployeesStatus(updatedStatus);
          }

          if (evalSheetName) {
            const evalSheet = workbook.Sheets[evalSheetName];
            const parsedEval = window.XLSX.utils.sheet_to_json(evalSheet, { defval: "" });
            if (parsedEval.length !== 0) {
              if (masterSheetName) {
                setDataStatus(`Excel Berhasil Dipetakan (${updatedStatusCount} Status Karyawan)`);
              } else {
                setDataStatus('Sheet Data Hasil Berhasil Dipetakan');
              }
              processParsedRawData(parsedEval);
              return;
            }
          }
        }

        // Fallback lembar pertama
        const firstSheetName = workbook.SheetNames[0];
        const worksheet = workbook.Sheets[firstSheetName];
        const parsedExcelFallback = window.XLSX.utils.sheet_to_json(worksheet, { defval: "" });
        
        if (parsedExcelFallback.length === 0) {
          setDataStatus("Gagal: Berkas Excel Kosong");
          return;
        }

        const fallbackKeys = Object.keys(parsedExcelFallback[0]);
        let hasStatusCol = fallbackKeys.some(k => k.toLowerCase().indexOf('status') !== -1);
        let hasNamaCol = fallbackKeys.some(k => k.toLowerCase().indexOf('nama') !== -1);

        if (hasStatusCol && hasNamaCol) {
          const updatedStatus = { ...employeesStatus };
          let updateCount = 0;
          parsedExcelFallback.forEach(row => {
            const name = (row['Nama'] || row['Nama Karyawan'] || '').trim().toUpperCase();
            const status = (row['Status'] || 'Active').trim();
            const joinDate = normalizeDate(row['Join Date'] || '');
            const exitDate = normalizeDate(row['Exit Date'] || '');
            if (name) {
              updatedStatus[name] = {
                status: status,
                joinDate: joinDate || "-",
                exitDate: status === "Inactive" ? (exitDate || "-") : null
              };
              updateCount++;
            }
          });
          setEmployeesStatus(updatedStatus);
          setDataStatus(`Master Status Diperbarui (${updateCount} Karyawan)`);
          return;
        }

        processParsedRawData(parsedExcelFallback);
      };
      reader.readAsArrayBuffer(file);
    } else {
      // CSV Parsing
      reader.onload = (e) => {
        const text = e.target.result;
        let delimiter = ",";
        const firstLine = text.split('\n')[0];
        if (firstLine.includes(';')) delimiter = ";";
        else if (firstLine.includes('\t')) delimiter = "\t";

        window.Papa.parse(text, {
          header: true,
          skipEmptyLines: 'greedy',
          delimiter: delimiter,
          dynamicTyping: false,
          complete: (results) => {
            const parsedCSV = results.data;
            if (parsedCSV.length === 0) {
              setDataStatus("Gagal: Berkas CSV Kosong");
              return;
            }

            const firstRowKeys = Object.keys(parsedCSV[0]);
            let hasStatusColumn = firstRowKeys.some(k => k.toLowerCase().indexOf('status') !== -1);
            let hasNamaColumn = firstRowKeys.some(k => k.toLowerCase().indexOf('nama') !== -1);

            if (hasStatusColumn && hasNamaColumn) {
              const updatedStatus = { ...employeesStatus };
              let updateCount = 0;
              parsedCSV.forEach(row => {
                const name = (row['Nama'] || row['Nama Karyawan'] || '').trim().toUpperCase();
                const status = (row['Status'] || 'Active').trim();
                const joinDate = normalizeDate(row['Join Date'] || '');
                const exitDate = normalizeDate(row['Exit Date'] || '');
                if (name) {
                  updatedStatus[name] = {
                    status: status,
                    joinDate: joinDate || "-",
                    exitDate: status === "Inactive" ? (exitDate || "-") : null
                  };
                  updateCount++;
                }
              });
              setEmployeesStatus(updatedStatus);
              setDataStatus(`Master Status Diperbarui (${updateCount} Karyawan)`);
              return;
            }

            processParsedRawData(parsedCSV);
          }
        });
      };
      reader.readAsText(file);
    }
  };

  // --- PRESET WAKTU CEPAT ---
  const setTimePresetHelper = (presetType) => {
    setTimePreset(presetType);
    if (originalData.length === 0) return;

    const validDates = originalData
      .map(d => d.Tanggal)
      .filter(Boolean)
      .sort();
      
    if (validDates.length === 0) return;
    
    const latestDateStr = validDates[validDates.length - 1]; 
    const latestDate = new Date(latestDateStr);

    let startDateVal = validDates[0];
    let endDateVal = latestDateStr;

    if (presetType === 'today') {
      startDateVal = latestDateStr;
      endDateVal = latestDateStr;
    } else if (presetType === 'weekly') {
      const prevWeek = new Date(latestDate);
      prevWeek.setDate(latestDate.getDate() - 6);
      startDateVal = prevWeek.toISOString().split('T')[0];
      endDateVal = latestDateStr;
    } else if (presetType === 'monthly') {
      const year = latestDate.getFullYear();
      const month = latestDate.getMonth(); 
      const startOfMonth = new Date(year, month, 1);
      startDateVal = startOfMonth.toISOString().split('T')[0];
      endDateVal = latestDateStr;
    }

    setCutoffStart(startDateVal);
    setCutoffEnd(endDateVal);
  };

  const resetFilters = () => {
    setFilterSku('ALL');
    setFilterKaryawan('ALL');
    setFilterStatus('ALL');
    setSearchQuery('');
    setTimePreset('all');
    if (originalData.length > 0) {
      const validDates = originalData
        .map(d => d.Tanggal)
        .filter(Boolean)
        .sort();
      if (validDates.length > 0) {
        setCutoffStart(validDates[0]);
        setCutoffEnd(validDates[validDates.length - 1]);
      }
    }
  };

  // --- RENDERING GRAPHS ---
  const renderMini3MonthChart = () => {
    if (miniChartRef.current) {
      miniChartRef.current.destroy();
    }

    const dayEmpMap = {};
    filteredData.forEach(d => {
      if (!d.Tanggal) return;
      const key = `${d.Tanggal}|${d.Karyawan}`;
      if (!dayEmpMap[key]) {
        dayEmpMap[key] = { date: d.Tanggal, qty: 0, upah: 0, targetQty: 0, targetRp: 0 };
      }
      dayEmpMap[key].qty += d.Qty || 0;
      dayEmpMap[key].upah += d.Upah || 0;
      if (d.TargetQty > dayEmpMap[key].targetQty) dayEmpMap[key].targetQty = d.TargetQty;
      if (d.TargetRp > dayEmpMap[key].targetRp) dayEmpMap[key].targetRp = d.TargetRp;
    });

    const monthlyMap = {};
    Object.keys(dayEmpMap).forEach(key => {
      const item = dayEmpMap[key];
      const dObj = new Date(item.date);
      const monthKey = `${dObj.getFullYear()}-${String(dObj.getMonth() + 1).padStart(2, '0')}`;
      
      if (!monthlyMap[monthKey]) {
        monthlyMap[monthKey] = {
          name: dObj.toLocaleString('id-ID', { month: 'long', year: 'numeric' }),
          achQtySum: 0,
          achRpSum: 0,
          count: 0
        };
      }
      
      const tQty = item.targetQty > 0 ? item.targetQty : 100;
      const tRp = item.targetRp > 0 ? item.targetRp : 124000;

      monthlyMap[monthKey].achQtySum += (item.qty / tQty) * 100;
      monthlyMap[monthKey].achRpSum += (item.upah / tRp) * 100;
      monthlyMap[monthKey].count += 1;
    });

    const sortedMonthKeys = Object.keys(monthlyMap).sort();
    let last3MonthsKeys = sortedMonthKeys.slice(-3);

    // Padding jika data bulan kurang dari 3
    if (last3MonthsKeys.length > 0 && last3MonthsKeys.length < 3) {
      while (last3MonthsKeys.length < 3) {
        const firstKey = last3MonthsKeys[0];
        const parts = firstKey.split('-');
        let prevYear = parseInt(parts[0], 10);
        let prevMonth = parseInt(parts[1], 10) - 1;
        if (prevMonth === 0) {
          prevMonth = 12;
          prevYear -= 1;
        }
        const prevKey = `${prevYear}-${String(prevMonth).padStart(2, '0')}`;
        last3MonthsKeys.unshift(prevKey);
        
        const dummyDate = new Date(prevYear, prevMonth - 1, 1);
        monthlyMap[prevKey] = {
          name: dummyDate.toLocaleString('id-ID', { month: 'long', year: 'numeric' }),
          achQtySum: 0,
          achRpSum: 0,
          count: 0
        };
      }
    }

    const labels = last3MonthsKeys.map(k => monthlyMap[k]?.name || k);
    const dataQtyPct = last3MonthsKeys.map(k => {
      const m = monthlyMap[k];
      return m && m.count > 0 ? Math.round(m.achQtySum / m.count) : 0;
    });
    const dataRpPct = last3MonthsKeys.map(k => {
      const m = monthlyMap[k];
      return m && m.count > 0 ? Math.round(m.achRpSum / m.count) : 0;
    });

    if (miniCanvasRef.current) {
      const ctx = miniCanvasRef.current.getContext('2d');
      miniChartRef.current = new window.Chart(ctx, {
        type: 'bar',
        data: {
          labels: labels,
          datasets: [
            {
              label: 'Pencapaian Qty (%)',
              data: dataQtyPct,
              backgroundColor: '#3b82f6',
              borderRadius: 6,
              barThickness: 16
            },
            {
              label: 'Pencapaian Rupiah (%)',
              data: dataRpPct,
              backgroundColor: '#10b981',
              borderRadius: 6,
              barThickness: 16
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'top',
              labels: { boxWidth: 10, font: { family: 'Plus Jakarta Sans', size: 10 } }
            }
          },
          scales: {
            x: { grid: { display: false }, ticks: { font: { family: 'Plus Jakarta Sans', size: 10 } } },
            y: {
              min: 0,
              max: 120,
              ticks: {
                font: { family: 'Plus Jakarta Sans', size: 9 },
                callback: function(val) { return val + '%'; }
              }
            }
          }
        }
      });
    }
  };

  const renderTrendLineChart = () => {
    if (trendChartRef.current) {
      trendChartRef.current.destroy();
    }

    const dayEmpMap = {};
    filteredData.forEach(d => {
      if (!d.Tanggal) return;
      const key = `${d.Tanggal}|${d.Karyawan}`;
      if (!dayEmpMap[key]) {
        dayEmpMap[key] = { date: d.Tanggal, qty: 0, upah: 0, targetQty: 0, targetRp: 0 };
      }
      dayEmpMap[key].qty += d.Qty || 0;
      dayEmpMap[key].upah += d.Upah || 0;
      if (d.TargetQty > dayEmpMap[key].targetQty) dayEmpMap[key].targetQty = d.TargetQty;
      if (d.TargetRp > dayEmpMap[key].targetRp) dayEmpMap[key].targetRp = d.TargetRp;
    });

    const dateMap = {};
    Object.keys(dayEmpMap).forEach(key => {
      const item = dayEmpMap[key];
      const dDate = item.date;
      if (!dateMap[dDate]) {
        dateMap[dDate] = { achQtySum: 0, achRpSum: 0, count: 0 };
      }
      const tQty = item.targetQty > 0 ? item.targetQty : 100;
      const tRp = item.targetRp > 0 ? item.targetRp : 124000;

      dateMap[dDate].achQtySum += (item.qty / tQty) * 100;
      dateMap[dDate].achRpSum += (item.upah / tRp) * 100;
      dateMap[dDate].count++;
    });

    const sortedDates = Object.keys(dateMap).sort();
    const qtyAchData = sortedDates.map(d => dateMap[d].count > 0 ? Math.round(dateMap[d].achQtySum / dateMap[d].count) : 0);
    const rpAchData = sortedDates.map(d => dateMap[d].count > 0 ? Math.round(dateMap[d].achRpSum / dateMap[d].count) : 0);

    const datasets = [];
    if (currentTrendView === 'both' || currentTrendView === 'qty') {
      datasets.push({
        label: 'Pencapaian Quantity (%)',
        data: qtyAchData,
        borderColor: '#2563eb',
        backgroundColor: 'rgba(37, 99, 235, 0.04)',
        borderWidth: 2.5,
        tension: 0.2,
        fill: true
      });
    }

    if (currentTrendView === 'both' || currentTrendView === 'rp') {
      datasets.push({
        label: 'Pencapaian Rupiah (%)',
        data: rpAchData,
        borderColor: '#10b981',
        backgroundColor: 'rgba(16, 185, 129, 0.04)',
        borderWidth: 2.5,
        tension: 0.2,
        fill: true
      });
    }

    if (trendCanvasRef.current) {
      const ctx = trendCanvasRef.current.getContext('2d');
      trendChartRef.current = new window.Chart(ctx, {
        type: 'line',
        data: { labels: sortedDates, datasets: datasets },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'top',
              labels: { boxWidth: 12, font: { family: 'Plus Jakarta Sans', size: 11 } }
            },
            tooltip: {
              callbacks: {
                label: (ctx) => `${ctx.dataset.label}: ${ctx.parsed.y}%`
              }
            }
          },
          scales: {
            x: { grid: { display: false }, ticks: { font: { family: 'Plus Jakarta Sans', size: 10 } } },
            y: {
              title: { display: true, text: 'Pencapaian (%)', font: { family: 'Plus Jakarta Sans', size: 10, weight: 'bold' } },
              ticks: {
                font: { family: 'Plus Jakarta Sans', size: 9 },
                callback: function(val) { return val + '%'; }
              },
              min: 0
            }
          }
        }
      });
    }
  };

  const renderTopSkuBarChart = () => {
    if (skuChartRef.current) {
      skuChartRef.current.destroy();
    }

    const skuMap = {};
    filteredData.forEach(d => {
      if (!(d.Qty > 0)) return;
      if (!skuMap[d.SKU]) {
        skuMap[d.SKU] = { qty: 0 };
      }
      skuMap[d.SKU].qty += d.Qty || 0;
    });

    const skus = Object.keys(skuMap)
      .filter(sku => skuMap[sku].qty > 0)
      .sort((a, b) => skuMap[b].qty - skuMap[a].qty)
      .slice(0, 5);
      
    const qtyData = skus.map(sku => skuMap[sku].qty);

    if (skuCanvasRef.current) {
      const ctx = skuCanvasRef.current.getContext('2d');
      skuChartRef.current = new window.Chart(ctx, {
        type: 'bar',
        data: {
          labels: skus.map(s => s.length > 20 ? s.substring(0, 18) + '...' : s),
          datasets: [{
            label: 'Total Quantity (Pcs)',
            data: qtyData,
            backgroundColor: '#4f46e5',
            borderRadius: 6
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: {
            x: {
              ticks: {
                font: { family: 'Plus Jakarta Sans', size: 9 },
                callback: (val) => val.toLocaleString('id-ID')
              }
            },
            y: { ticks: { font: { family: 'Plus Jakarta Sans', size: 9 } } }
          }
        }
      });
    }
  };

  // --- DATA COMPUTATION UNTUK KPI ---
  const getAggregatedData = () => {
    let totalQty = 0;
    let totalUpah = 0;
    const dayEmpMap = {};
    const uniqueKaryawan = new Set();

    filteredData.forEach(d => {
      totalQty += d.Qty || 0;
      totalUpah += d.Upah || 0;
      uniqueKaryawan.add(d.Karyawan);
      
      if (!d.Tanggal) return;
      const key = `${d.Tanggal}|${d.Karyawan}`;
      if (!dayEmpMap[key]) {
        dayEmpMap[key] = { qty: 0, upah: 0, targetQty: 0, targetRp: 0 };
      }
      dayEmpMap[key].qty += d.Qty || 0;
      dayEmpMap[key].upah += d.Upah || 0;
      if (d.TargetQty > dayEmpMap[key].targetQty) dayEmpMap[key].targetQty = d.TargetQty;
      if (d.TargetRp > dayEmpMap[key].targetRp) dayEmpMap[key].targetRp = d.TargetRp;
    });

    let totalDaysCount = 0;
    let totalQtyAchSum = 0;
    let totalRpAchSum = 0;

    Object.keys(dayEmpMap).forEach(k => {
      totalDaysCount++;
      const item = dayEmpMap[k];
      const tQty = item.targetQty > 0 ? item.targetQty : 100;
      const tRp = item.targetRp > 0 ? item.targetRp : 124000;

      totalQtyAchSum += (item.qty / tQty) * 100;
      totalRpAchSum += (item.upah / tRp) * 100;
    });

    let activeCount = 0;
    let inactiveCount = 0;
    uniqueKaryawan.forEach(name => {
      const empData = employeesStatus[name.toUpperCase()];
      const status = empData ? empData.status : 'Active';
      if (status === 'Active') activeCount++;
      else inactiveCount++;
    });

    const avgQtyAchievement = totalDaysCount > 0 ? (totalQtyAchSum / totalDaysCount) : 0;
    const avgRpAchievement = totalDaysCount > 0 ? (totalRpAchSum / totalDaysCount) : 0;
    const avgWagePerItem = filteredData.length > 0 ? (totalUpah / filteredData.length) : 0;
    const avgWagePerDayEmployee = totalDaysCount > 0 ? Math.round(totalUpah / totalDaysCount) : 0;

    return {
      totalQty,
      totalUpah,
      uniqueKaryawanCount: uniqueKaryawan.size,
      activeCount,
      inactiveCount,
      avgQtyAchievement: Math.round(avgQtyAchievement),
      avgRpAchievement: Math.round(avgRpAchievement),
      avgWagePerItem: Math.round(avgWagePerItem),
      avgWagePerDayEmployee,
      dayEmpMap
    };
  };

  const kpis = getAggregatedData();

  // Membangun daftar karyawan untuk tabel & leaderboard
  const getEmployeesTableData = () => {
    const employeeMap = {};
    Object.keys(kpis.dayEmpMap).forEach(key => {
      const item = kpis.dayEmpMap[key];
      const empName = item.emp || key.split('|')[1];
      const date = key.split('|')[0];
      
      if (!employeeMap[empName]) {
        employeeMap[empName] = {
          nama: empName, qty: 0, rupiah: 0, achSum: 0, achCount: 0, achQtySum: 0, days: new Set()
        };
      }
      employeeMap[empName].qty += item.qty;
      employeeMap[empName].rupiah += item.upah;
      employeeMap[empName].days.add(date);

      const tRp = item.targetRp > 0 ? item.targetRp : 124000;
      const tQty = item.targetQty > 0 ? item.targetQty : 100;

      employeeMap[empName].achSum += (item.upah / tRp) * 100;
      employeeMap[empName].achQtySum += (item.qty / tQty) * 100;
      employeeMap[empName].achCount++;
    });

    return Object.values(employeeMap);
  };

  const employeesTableList = getEmployeesTableData();
  const sortedLeaderboard = [...employeesTableList].sort((a, b) => b.qty - a.qty);

  // Detail Modal Karyawan
  const handleShowDetail = (empName) => {
    const empData = filteredData.filter(d => d.Karyawan.toUpperCase() === empName.toUpperCase());
    if (empData.length === 0) return;

    const info = employeesStatus[empName.toUpperCase()] || { status: 'Active', joinDate: '-', exitDate: null };
    let totalQty = 0;
    let totalRp = 0;
    const uniqueDays = new Set();

    empData.forEach(d => {
      totalQty += d.Qty || 0;
      totalRp += d.Upah || 0;
      uniqueDays.add(d.Tanggal);
    });

    setSelectedEmployee({
      nama: empName,
      status: info.status,
      joinDate: info.joinDate,
      exitDate: info.exitDate,
      totalQty,
      totalRp,
      totalDays: uniqueDays.size,
      records: empData
    });
    setIsModalOpen(true);
  };

  return (
    <div className="bg-slate-50 text-slate-800 min-h-screen flex flex-col font-sans">
      
      {/* Header */}
      <header className="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center space-x-3">
            <div className="bg-blue-600 text-white p-2 rounded-xl shadow-md shadow-blue-200">
              <LayoutDashboard className="w-6 h-6" />
            </div>
            <div>
              <h1 className="text-lg font-bold text-slate-900 tracking-tight">SMJ Productivity Hub</h1>
              <p className="text-xs text-slate-500 font-medium">Monitoring Pemagangan • Rupiah & Quantity</p>
            </div>
          </div>
          
          {/* Status Koneksi */}
          <div className="flex items-center space-x-4">
            <div className="hidden md:flex items-center space-x-2 text-xs bg-slate-100 px-3 py-1.5 rounded-lg border border-slate-200">
              <span className="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
              <span className="font-semibold text-slate-700">{dataStatus}</span>
            </div>
            {/* Tab Navigasi */}
            <div className="bg-slate-100 p-1 rounded-xl border border-slate-200 flex space-x-1">
              <button 
                onClick={() => setActiveTab('dashboard')}
                className={`px-4 py-1.5 rounded-lg text-sm font-semibold transition ${
                  activeTab === 'dashboard' ? 'bg-white text-blue-600 shadow-sm' : 'text-slate-600 hover:text-slate-900'
                }`}
              >
                Dashboard
              </button>
              <button 
                onClick={() => setActiveTab('blueprint')}
                className={`px-4 py-1.5 rounded-lg text-sm font-semibold transition ${
                  activeTab === 'blueprint' ? 'bg-white text-blue-600 shadow-sm' : 'text-slate-600 hover:text-slate-900'
                }`}
              >
                Looker Studio Blueprint
              </button>
            </div>
          </div>
        </div>
      </header>

      <main className="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 flex flex-col gap-6">
        
        {/* PANEL FILTER UTAMA */}
        {activeTab === 'dashboard' && (
          <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm space-y-4">
            
            {/* Unggah & Preset Waktu */}
            <div className="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-4 border-b border-slate-100">
              <div className="flex-grow max-w-xl">
                <div className="flex items-center space-x-3">
                  <div className="bg-indigo-50 text-indigo-600 p-2 rounded-lg">
                    <UploadCloud className="w-5 h-5" />
                  </div>
                  <div className="flex-grow">
                    <label className="block text-xs font-bold text-slate-500 uppercase tracking-wider mb-1">Unggah Raw Data / Master Karyawan</label>
                    <div className="flex items-center gap-2">
                      <input 
                        type="file" 
                        id="csv-file-input" 
                        accept=".csv, .xlsx, .xls" 
                        className="hidden" 
                        onChange={handleFileUpload}
                      />
                      <button 
                        onClick={() => document.getElementById('csv-file-input').click()} 
                        className="bg-indigo-50 hover:bg-indigo-100 text-indigo-700 text-xs font-semibold py-2 px-3 rounded-lg border border-indigo-200 transition"
                      >
                        Pilih Berkas Excel / CSV
                      </button>
                      <span className="text-xs text-slate-400 truncate max-w-[240px]">
                        Mendukung data pemagangan .csv, .xlsx, .xls
                      </span>
                    </div>
                  </div>
                </div>
              </div>

              {/* Preset Waktu Cepat */}
              <div className="flex flex-col sm:flex-row sm:items-center gap-3">
                <span className="text-xs font-bold text-slate-500 uppercase tracking-wider">Preset Waktu:</span>
                <div className="bg-slate-100 p-1 rounded-xl border border-slate-200 flex space-x-1">
                  {['all', 'today', 'weekly', 'monthly'].map(p => (
                    <button
                      key={p}
                      onClick={() => setTimePresetHelper(p)}
                      className={`px-3 py-1.5 rounded-lg text-xs font-semibold transition ${
                        timePreset === p ? 'bg-white text-blue-600 shadow-sm' : 'text-slate-600 hover:text-slate-900'
                      }`}
                    >
                      {p === 'all' ? 'Semua Waktu' : p === 'today' ? 'Hari Ini' : p === 'weekly' ? 'Minggu Ini' : 'Bulan Ini'}
                    </button>
                  ))}
                </div>
              </div>
            </div>

            {/* Filter Spesifik & Rentang Penanggalan */}
            <div className="flex flex-col gap-4">
              <div className="flex flex-wrap items-center justify-between gap-4">
                {/* Pembatas Rentang Penanggalan */}
                <div className="flex flex-wrap items-center gap-3">
                  <div>
                    <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Tanggal Mulai (Cut-Off)</label>
                    <input 
                      type="date" 
                      value={cutoffStart}
                      onChange={(e) => { setCutoffStart(e.target.value); setTimePreset('custom'); }}
                      className="bg-slate-50 border border-slate-200 rounded-lg text-xs p-2 focus:ring-2 focus:ring-blue-500 font-medium" 
                    />
                  </div>
                  <div className="self-end text-slate-400 text-xs mb-2">s/d</div>
                  <div>
                    <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Tanggal Akhir (Cut-Off)</label>
                    <input 
                      type="date" 
                      value={cutoffEnd}
                      onChange={(e) => { setCutoffEnd(e.target.value); setTimePreset('custom'); }}
                      className="bg-slate-50 border border-slate-200 rounded-lg text-xs p-2 focus:ring-2 focus:ring-blue-500 font-medium" 
                    />
                  </div>
                </div>

                {/* Dropdown Filter */}
                <div className="flex flex-wrap items-center gap-3">
                  <div className="w-36 sm:w-40">
                    <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Filter SKU</label>
                    <select 
                      value={filterSku} 
                      onChange={(e) => setFilterSku(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 rounded-lg text-xs p-2 focus:ring-2 focus:ring-blue-500 font-medium"
                    >
                      <option value="ALL">Semua SKU</option>
                      {skuOptions.map(sku => (
                        <option key={sku} value={sku}>{sku}</option>
                      ))}
                    </select>
                  </div>

                  <div className="w-36 sm:w-44 flex flex-col">
                    <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Filter Karyawan</label>
                    <select 
                      value={filterKaryawan} 
                      onChange={(e) => setFilterKaryawan(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 rounded-lg text-xs p-2 focus:ring-2 focus:ring-blue-500 font-medium"
                    >
                      <option value="ALL">Semua Karyawan</option>
                      {karyawanOptions.map(k => (
                        <option key={k} value={k}>{k}</option>
                      ))}
                    </select>
                  </div>

                  <div className="w-32 sm:w-36">
                    <label className="block text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1">Status Karyawan</label>
                    <select 
                      value={filterStatus}
                      onChange={(e) => setFilterStatus(e.target.value)}
                      className="w-full bg-slate-50 border border-slate-200 rounded-lg text-xs p-2 focus:ring-2 focus:ring-blue-500 font-medium"
                    >
                      <option value="ALL">Semua Status</option>
                      <option value="Active">Aktif (Active)</option>
                      <option value="Inactive">Selesai (Inactive)</option>
                    </select>
                  </div>

                  <div className="self-end">
                    <button 
                      onClick={resetFilters} 
                      className="text-slate-500 hover:text-red-500 text-xs font-medium flex items-center gap-1.5 p-2 bg-slate-50 hover:bg-red-50 rounded-lg border border-slate-200 hover:border-red-100 transition"
                    >
                      <RotateCcw className="w-3.5 h-3.5" /> Reset
                    </button>
                  </div>
                </div>
              </div>

              {/* Tampilkan Join Date Dinamis jika Filter 1 Karyawan Aktif */}
              {filterKaryawan !== 'ALL' && employeesStatus[filterKaryawan.toUpperCase()] && (
                <div className="p-3.5 bg-blue-50 border border-blue-100 rounded-xl">
                  <div className="flex flex-wrap gap-8 text-xs font-medium text-slate-700">
                    <div className="flex items-center gap-2">
                      <Calendar className="w-4 h-4 text-blue-600" />
                      <span>Tanggal Gabung:</span>
                      <span className="font-extrabold text-blue-900">{employeesStatus[filterKaryawan.toUpperCase()].joinDate || "-"}</span>
                    </div>
                    {employeesStatus[filterKaryawan.toUpperCase()].status === "Inactive" && (
                      <div className="flex items-center gap-2">
                        <CalendarOff className="w-4 h-4 text-red-500" />
                        <span>Tanggal Keluar:</span>
                        <span className="font-extrabold text-red-600">{employeesStatus[filterKaryawan.toUpperCase()].exitDate || "-"}</span>
                      </div>
                    )}
                  </div>
                </div>
              )}

              {/* Info Guardrail */}
              <div className="bg-emerald-50 border border-emerald-100 text-emerald-800 rounded-xl px-4 py-2.5 text-xs flex items-center gap-2">
                <ShieldCheck className="w-4 h-4 text-emerald-600 flex-shrink-0" />
                <span>
                  <strong>Saringan Data Realistis Aktif:</strong> SKU tanpa target capaian atau rate upah dinonaktifkan secara otomatis dari semua grafik, tabel, dan performa individu.
                </span>
              </div>
            </div>
          </div>
        )}

        {/* VIEW TAB 1: DASBOR PRODUKTIVITAS */}
        {activeTab === 'dashboard' && (
          <div className="space-y-6">
            
            {/* HISTORICAL TREND RATA-RATA HARIAN 3 BULAN */}
            <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm">
              <div className="flex flex-col md:flex-row items-start md:items-center justify-between border-b border-slate-100 pb-4 mb-4 gap-4">
                <div>
                  <span className="bg-indigo-100 text-indigo-800 text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Historical Trend</span>
                  <h4 className="text-sm font-bold text-slate-900 mt-1.5">Summary Average Achievement (3 Bulan Terakhir)</h4>
                  <p className="text-xs text-slate-500">Rerata persentase pencapaian upah &amp; kuantitas individu terhadap target harian di periode cut-off terpilih secara harian.</p>
                </div>
                <div className="flex items-center gap-3">
                  <span className="text-xs text-slate-400 font-semibold">
                    Cakupan: {cutoffStart ? normalizeDate(cutoffStart) : '...'} s/d {cutoffEnd ? normalizeDate(cutoffEnd) : '...'}
                  </span>
                </div>
              </div>
              
              <div className="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                <div className="lg:col-span-5 grid grid-cols-2 gap-4">
                  {/* Qty Achievement Card */}
                  <div className="bg-slate-50 border border-slate-200/60 p-4 rounded-xl">
                    <span className="text-[10px] font-bold text-slate-400 uppercase tracking-wider block mb-1">Avg Daily [Base On Qty]</span>
                    <div className="flex items-baseline space-x-2">
                      <span className="text-3xl font-black text-slate-900">{kpis.avgQtyAchievement}%</span>
                      <span className={`text-[10px] font-bold px-1.5 py-0.5 rounded-full ${
                        kpis.avgQtyAchievement >= 90 ? 'bg-emerald-100 text-emerald-800' : kpis.avgQtyAchievement >= 70 ? 'bg-amber-100 text-amber-800' : 'bg-red-100 text-red-800'
                      }`}>
                        {kpis.avgQtyAchievement >= 90 ? 'Bagus' : kpis.avgQtyAchievement >= 70 ? 'Cukup' : 'Rendah'}
                      </span>
                    </div>
                    <p className="text-[10px] text-slate-500 mt-2">Rerata capaian fisik harian per orang</p>
                  </div>

                  {/* Rupiah Achievement Card */}
                  <div className="bg-slate-50 border border-slate-200/60 p-4 rounded-xl">
                    <span className="text-[10px] font-bold text-slate-400 uppercase tracking-wider block mb-1">Avg Daily [Base On RP]</span>
                    <div className="flex items-baseline space-x-2">
                      <span className="text-3xl font-black text-slate-900">{kpis.avgRpAchievement}%</span>
                      <span className={`text-[10px] font-bold px-1.5 py-0.5 rounded-full ${
                        kpis.avgRpAchievement >= 90 ? 'bg-emerald-100 text-emerald-800' : kpis.avgRpAchievement >= 70 ? 'bg-amber-100 text-amber-800' : 'bg-red-100 text-red-800'
                      }`}>
                        {kpis.avgRpAchievement >= 90 ? 'Bagus' : kpis.avgRpAchievement >= 70 ? 'Cukup' : 'Rendah'}
                      </span>
                    </div>
                    <p className="text-[10px] text-slate-500 mt-2">Rerata capaian upah harian per orang</p>
                  </div>
                </div>

                {/* Grafik Batang Mini 3 Bulan */}
                <div className="lg:col-span-7 h-40 relative">
                  <canvas ref={miniCanvasRef}></canvas>
                </div>
              </div>
            </div>

            {/* KARTU KPI METRIK UTAMA */}
            <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
              
              {/* Qty Card */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden group hover:border-blue-300 transition duration-300">
                <div className="relative flex items-center justify-between mb-3">
                  <span className="text-xs font-bold text-slate-500 uppercase tracking-wider">Total Quantity (Pcs)</span>
                  <div className="bg-blue-100 text-blue-600 p-2 rounded-xl">
                    <Package className="w-5 h-5" />
                  </div>
                </div>
                <div>
                  <h3 className="text-2xl font-extrabold text-slate-900">{kpis.totalQty.toLocaleString('id-ID')}</h3>
                  <p className="text-xs text-slate-500 mt-1 flex items-center gap-1">
                    <span className="text-emerald-500 font-semibold flex items-center"><TrendingUp className="w-3 h-3 mr-0.5" /> 100%</span>
                    pada filter terpilih
                  </p>
                </div>
              </div>

              {/* Rupiah Card */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden group hover:border-emerald-300 transition duration-300">
                <div className="relative flex items-center justify-between mb-3">
                  <span className="text-xs font-bold text-slate-500 uppercase tracking-wider">Total Upah Borongan</span>
                  <div className="bg-emerald-100 text-emerald-600 p-2 rounded-xl">
                    <Banknote className="w-5 h-5" />
                  </div>
                </div>
                <div>
                  <h3 className="text-2xl font-extrabold text-slate-900">Rp {kpis.totalUpah.toLocaleString('id-ID')}</h3>
                  <div className="text-xs text-slate-500 mt-1.5 space-y-1 border-t border-slate-100 pt-1.5">
                    <div className="flex items-center justify-between">
                      <span>Rerata Gaji/Hari:</span>
                      <span className="text-indigo-600 font-bold">Rp {kpis.avgWagePerDayEmployee.toLocaleString('id-ID')}</span>
                    </div>
                  </div>
                </div>
              </div>

              {/* Achievement Card */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden group hover:border-amber-300 transition duration-300">
                <div className="relative flex items-center justify-between mb-2">
                  <span className="text-xs font-bold text-slate-500 uppercase tracking-wider">Pencapaian Harian</span>
                  <div className="bg-amber-100 text-amber-600 p-2 rounded-xl">
                    <Award className="w-5 h-5" />
                  </div>
                </div>
                <div className="space-y-2">
                  <div>
                    <div className="flex justify-between items-center text-[11px] font-semibold text-slate-600 mb-0.5">
                      <span>[Base On Qty]</span>
                      <span className="text-slate-900 font-bold" id="kpi-avg-ach-qty">{kpis.avgQtyAchievement}%</span>
                    </div>
                    <div className="w-full bg-slate-100 h-1.5 rounded-full overflow-hidden">
                      <div className="bg-blue-600 h-full rounded-full transition-all duration-500" style={{ width: `${Math.min(kpis.avgQtyAchievement, 100)}%` }}></div>
                    </div>
                  </div>
                  <div>
                    <div className="flex justify-between items-center text-[11px] font-semibold text-slate-600 mb-0.5">
                      <span>[Base On RP]</span>
                      <span className="text-slate-900 font-bold" id="kpi-avg-ach-rp">{kpis.avgRpAchievement}%</span>
                    </div>
                    <div className="w-full bg-slate-100 h-1.5 rounded-full overflow-hidden">
                      <div className="bg-emerald-600 h-full rounded-full transition-all duration-500" style={{ width: `${Math.min(kpis.avgRpAchievement, 100)}%` }}></div>
                    </div>
                  </div>
                </div>
              </div>

              {/* Karyawan Terpantau Card */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm relative overflow-hidden group hover:border-indigo-300 transition duration-300">
                <div className="relative flex items-center justify-between mb-3">
                  <span className="text-xs font-bold text-slate-500 uppercase tracking-wider">Karyawan Terpantau</span>
                  <div className="bg-indigo-100 text-indigo-600 p-2 rounded-xl">
                    <Users className="w-5 h-5" />
                  </div>
                </div>
                <div>
                  <h3 className="text-2xl font-extrabold text-slate-900">{kpis.uniqueKaryawanCount}</h3>
                  <div className="text-xs text-slate-500 mt-1 flex items-center gap-x-2 font-medium">
                    <span className="flex items-center gap-1">
                      <span className="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
                      <span className="font-bold text-slate-700">{kpis.activeCount}</span> Aktif
                    </span>
                    <span className="text-slate-300">•</span>
                    <span className="flex items-center gap-1">
                      <span className="w-2.5 h-2.5 rounded-full bg-slate-400"></span>
                      <span className="font-bold text-slate-700">{kpis.inactiveCount}</span> Keluar
                    </span>
                  </div>
                </div>
              </div>

            </div>

            {/* GRAFIK UTAMA & TOP SKU */}
            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              {/* Grafik Tren Harian */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm lg:col-span-2">
                <div className="flex items-center justify-between mb-4">
                  <div>
                    <h4 className="text-sm font-bold text-slate-900">Tren % Rerata Pencapaian Harian</h4>
                    <p className="text-xs text-slate-500">Pergerakan persentase terhadap target harian</p>
                  </div>
                  <div className="bg-slate-100 p-1 rounded-lg border border-slate-200 flex text-xs font-semibold">
                    <button 
                      onClick={() => setCurrentTrendView('both')}
                      className={`px-2.5 py-1 rounded ${currentTrendView === 'both' ? 'bg-white text-slate-800 shadow-sm' : 'text-slate-600'}`}
                    >
                      Semua
                    </button>
                    <button 
                      onClick={() => setCurrentTrendView('qty')}
                      className={`px-2.5 py-1 rounded ${currentTrendView === 'qty' ? 'bg-white text-slate-800 shadow-sm' : 'text-slate-600'}`}
                    >
                      [Base On Qty] (%)
                    </button>
                    <button 
                      onClick={() => setCurrentTrendView('rp')}
                      className={`px-2.5 py-1 rounded ${currentTrendView === 'rp' ? 'bg-white text-slate-800 shadow-sm' : 'text-slate-600'}`}
                    >
                      [Base On RP] (%)
                    </button>
                  </div>
                </div>
                <div className="h-80 relative">
                  <canvas ref={trendCanvasRef}></canvas>
                </div>
              </div>

              {/* Kontribusi SKU Tertinggi */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col justify-between">
                <div>
                  <h4 className="text-sm font-bold text-slate-900 mb-1">Top SKU Terlaris</h4>
                  <p className="text-xs text-slate-500 mb-4 font-sans">SKU dengan kontribusi kuantitas (Qty) pengerjaan tertinggi</p>
                  <div className="h-64 relative">
                    <canvas ref={skuCanvasRef}></canvas>
                  </div>
                </div>
                <div className="mt-2 text-[10px] text-slate-400 text-center italic border-t border-slate-100 pt-3">
                  Pilih SKU di filter atas untuk analisis detail
                </div>
              </div>
            </div>

            {/* LEADERBOARD & DETAIL TABEL */}
            <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
              
              {/* Leaderboard */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm lg:col-span-4 flex flex-col">
                <div className="flex items-center justify-between mb-4">
                  <div>
                    <h4 className="text-sm font-bold text-slate-900">Leaderboard Karyawan Magang</h4>
                    <p className="text-xs text-slate-500 font-sans">Peringkat performa produktivitas pengerjaan fisik</p>
                  </div>
                  <span className="bg-amber-100 text-amber-800 text-[10px] font-bold px-2 py-0.5 rounded-full flex items-center gap-1">
                    <Crown className="w-3 h-3" /> Top Star
                  </span>
                </div>
                
                <div className="space-y-3 overflow-y-auto max-h-[420px] custom-scrollbar pr-1 flex-grow">
                  {sortedLeaderboard.length === 0 ? (
                    <div className="text-center py-8 text-slate-400">
                      <Frown className="w-8 h-8 mx-auto mb-2 text-slate-300" />
                      Tidak ada data aktif untuk filter ini
                    </div>
                  ) : (
                    sortedLeaderboard.map((emp, index) => {
                      const empData = employeesStatus[emp.nama.toUpperCase()];
                      const status = empData ? empData.status : 'Active';
                      const avgDailyQty = emp.days.size > 0 ? Math.round(emp.qty / emp.days.size) : 0;
                      const avgDailyRp = emp.days.size > 0 ? Math.round(emp.rupiah / emp.days.size) : 0;
                      const avgAchRp = Math.round(emp.achSum / (emp.achCount || 1));
                      const avgAchQty = Math.round(emp.achQtySum / (emp.achCount || 1));

                      return (
                        <div 
                          key={emp.nama}
                          onClick={() => handleShowDetail(emp.nama)}
                          className="flex flex-col p-3 bg-slate-50 hover:bg-slate-100 border border-slate-200/50 rounded-xl transition cursor-pointer gap-2"
                        >
                          <div className="flex items-center justify-between">
                            <div className="flex items-center space-x-3">
                              <span className={`w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold ${
                                index === 0 ? 'bg-amber-100 text-amber-700' : index === 1 ? 'bg-slate-150 text-slate-700' : index === 2 ? 'bg-orange-100 text-orange-700' : 'text-slate-400'
                              }`}>
                                {index + 1}
                              </span>
                              <div>
                                <div className="font-bold text-slate-900 text-xs flex items-center gap-1.5">
                                  {emp.nama}
                                  <span className={`text-[9px] px-1.5 py-0.5 rounded-full font-bold ${status === 'Active' ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-200 text-slate-600'}`}>
                                    {status === 'Active' ? 'Aktif' : 'Selesai'}
                                  </span>
                                </div>
                                <div className="text-[10px] text-slate-400 font-medium">
                                  Kerja: {emp.days.size} Hari (~{(emp.days.size / 6).toFixed(1)} Minggu)
                                </div>
                              </div>
                            </div>
                            <div className="text-right">
                              <span className="text-xs font-bold text-indigo-600 block">Rp {emp.rupiah.toLocaleString('id-ID')}</span>
                              <span className="text-[9px] text-slate-400 block">[Base On RP]: {avgAchRp}%</span>
                              <span className="text-[9px] text-blue-600 font-semibold block">[Base On Qty]: {avgAchQty}%</span>
                            </div>
                          </div>
                          
                          <div className="grid grid-cols-2 gap-2 pt-1.5 border-t border-slate-200/60 text-[10px] text-slate-500 font-medium">
                            <div className="flex items-center gap-1">
                              <PackageCheck className="w-3.5 h-3.5 text-blue-500" />
                              <span>Ø Qty: <strong>{avgDailyQty.toLocaleString('id-ID')} Pcs</strong>/hari</span>
                            </div>
                            <div className="flex items-center gap-1 justify-end">
                              <Coins className="w-3.5 h-3.5 text-emerald-500" />
                              <span>Ø Gaji: <strong>Rp {avgDailyRp.toLocaleString('id-ID')}</strong>/hari</span>
                            </div>
                          </div>
                        </div>
                      );
                    })
                  )}
                </div>
              </div>

              {/* Tabel Rincian */}
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm lg:col-span-8 flex flex-col">
                <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                  <div>
                    <h4 className="text-sm font-bold text-slate-900">Tabel Rincian Kinerja Karyawan</h4>
                    <p className="text-xs text-slate-500">Gunakan kolom pencarian untuk audit individual cepat</p>
                  </div>
                  <div className="relative w-full sm:w-64">
                    <Search className="h-4 w-4 text-slate-400 absolute left-3 top-2" />
                    <input 
                      type="text" 
                      placeholder="Cari nama karyawan..." 
                      value={searchQuery}
                      onChange={(e) => setSearchQuery(e.target.value)}
                      className="block w-full pl-9 pr-3 py-1.5 bg-slate-50 border border-slate-200 rounded-lg text-xs font-medium placeholder-slate-400 focus:outline-none focus:ring-2 focus:ring-blue-500" 
                    />
                  </div>
                </div>

                <div className="overflow-x-auto custom-scrollbar border border-slate-100 rounded-xl flex-grow">
                  <table className="min-w-full divide-y divide-slate-100 text-xs">
                    <thead className="bg-slate-50 font-bold text-slate-500 uppercase tracking-wider text-[10px] border-b border-slate-200">
                      <tr>
                        <th className="px-4 py-3 text-left">Karyawan</th>
                        <th className="px-4 py-3 text-center">Waktu Kerja</th>
                        <th className="px-4 py-3 text-right">Total Qty (Pcs)</th>
                        <th className="px-4 py-3 text-right">Total Rupiah (Rp)</th>
                        <th className="px-4 py-3 text-right">Avg Achievement %</th>
                        <th className="px-4 py-3 text-center">Status</th>
                        <th className="px-4 py-3 text-center">Detail</th>
                      </tr>
                    </thead>
                    <tbody className="divide-y divide-slate-100 font-medium text-slate-700">
                      {employeesTableList.length === 0 ? (
                        <tr>
                          <td colSpan="7" className="px-4 py-8 text-center text-slate-400">
                            Tidak ada rincian data karyawan pada filter terpilih
                          </td>
                        </tr>
                      ) : (
                        employeesTableList.map(emp => {
                          const empData = employeesStatus[emp.nama.toUpperCase()];
                          const status = empData ? empData.status : 'Active';
                          const avgAchRp = Math.round(emp.achSum / (emp.achCount || 1));
                          const avgAchQty = Math.round(emp.achQtySum / (emp.achCount || 1));
                          const totalDays = emp.days.size;
                          const avgDailyQty = totalDays > 0 ? Math.round(emp.qty / totalDays) : 0;
                          const avgDailyRp = totalDays > 0 ? Math.round(emp.rupiah / totalDays) : 0;

                          return (
                            <tr key={emp.nama} className="hover:bg-slate-50 transition border-b border-slate-100">
                              <td className="px-4 py-3 font-semibold text-slate-900 whitespace-nowrap">{emp.nama}</td>
                              <td className="px-4 py-3 text-center">
                                <div className="text-slate-800 font-bold">{totalDays} hari</div>
                                <div className="text-[10px] text-slate-400">~{(totalDays / 6).toFixed(1)} minggu</div>
                              </td>
                              <td className="px-4 py-3 text-right font-sans">
                                <div className="text-slate-800 font-bold">{emp.qty.toLocaleString('id-ID')} Pcs</div>
                                <div className="text-[10px] text-slate-400">Ø: <strong className="text-blue-600">{avgDailyQty.toLocaleString('id-ID')}</strong> /hari</div>
                              </td>
                              <td className="px-4 py-3 text-right font-sans">
                                <div className="text-indigo-600 font-extrabold">Rp {emp.rupiah.toLocaleString('id-ID')}</div>
                                <div className="text-[10px] text-slate-400">Ø: <strong className="text-emerald-600">Rp {avgDailyRp.toLocaleString('id-ID')}</strong> /hari</div>
                              </td>
                              <td className="px-4 py-3 text-right font-sans">
                                <div className="text-slate-700 font-bold">[Base On RP]: {avgAchRp}%</div>
                                <div className="text-blue-600 font-semibold text-[10px]">[Base On Qty]: {avgAchQty}%</div>
                              </td>
                              <td className="px-4 py-3 text-center">
                                <span className={`text-[10px] px-2 py-0.5 rounded-full font-bold inline-block ${status === 'Active' ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-600'}`}>
                                  {status}
                                </span>
                              </td>
                              <td className="px-4 py-3 text-center">
                                <button 
                                  onClick={() => handleShowDetail(emp.nama)}
                                  className="text-blue-600 hover:text-blue-800 p-1.5 hover:bg-blue-50 rounded-lg transition inline-flex items-center"
                                >
                                  <Eye className="w-4 h-4" />
                                </button>
                              </td>
                            </tr>
                          );
                        })
                      )}
                    </tbody>
                  </table>
                </div>
              </div>

            </div>
          </div>
        )}

        {/* VIEW TAB 2: LOOKER STUDIO BLUEPRINT */}
        {activeTab === 'blueprint' && (
          <div className="space-y-6">
            <div className="bg-gradient-to-r from-blue-900 to-indigo-950 text-white p-6 rounded-3xl border border-blue-950 shadow-xl relative overflow-hidden">
              <div className="relative z-10 flex flex-col md:flex-row md:items-center justify-between gap-6">
                <div className="max-w-2xl">
                  <div className="bg-blue-800 text-blue-200 text-xs font-bold px-3 py-1 rounded-full w-max mb-3 uppercase tracking-widest">SMJ Implementation Blueprint</div>
                  <h2 className="text-2xl font-black tracking-tight mb-2 font-sans">Panduan Integrasi Formula ke Google Looker Studio</h2>
                  <p className="text-sm text-blue-100 leading-relaxed font-sans">
                    Google Looker Studio mempermudah pembuatan kalkulasi rata-rata per hari dan konversi waktu kerja ke satuan minggu secara instan tanpa perlu memelihara database yang rumit.
                  </p>
                </div>
                <div className="flex-shrink-0">
                  <a href="https://lookerstudio.google.com" target="_blank" rel="noreferrer" className="bg-white hover:bg-slate-100 text-blue-950 px-5 py-3 rounded-xl font-bold text-sm shadow-md transition flex items-center gap-2">
                    Buka Looker Studio <ExternalLink className="w-4 h-4" />
                  </a>
                </div>
              </div>
            </div>

            <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
              
              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col">
                <div className="flex items-center space-x-3 mb-4">
                  <div className="bg-blue-50 text-blue-600 p-2.5 rounded-xl">
                    <Calendar className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="text-sm font-bold text-slate-900">1. Formula Minggu Kerja</h3>
                    <p className="text-[11px] text-slate-500">Konversi keunikan hari kerja aktif</p>
                  </div>
                </div>
                <div className="space-y-4 flex-grow text-xs leading-relaxed text-slate-600">
                  <p>Untuk menghitung taksiran jumlah minggu dari total kehadiran karyawan secara dinamis, buatlah **Calculated Field** baru:</p>
                  <div className="space-y-2">
                    <h4 className="font-bold text-slate-800">Formula Minggu Kerja (Asumsi 6 hari/minggu):</h4>
                    <div className="bg-slate-50 p-2.5 rounded border border-slate-200 font-mono text-[10px] text-blue-800">
                      COUNT_DISTINCT(Tanggal) / 6
                    </div>
                  </div>
                  <p className="text-[11px] text-slate-400">Gunakan metrik hasil calculated ini ke dalam scorecard Anda untuk perbandingan yang adil.</p>
                </div>
              </div>

              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col">
                <div className="flex items-center space-x-3 mb-4">
                  <div className="bg-indigo-50 text-indigo-600 p-2.5 rounded-xl">
                    <TrendingUp className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="text-sm font-bold text-slate-900">2. Rata-Rata Produktivitas</h3>
                    <p className="text-[11px] text-slate-500 font-sans">Rerata Quantity &amp; Upah per Hari</p>
                  </div>
                </div>
                <div className="space-y-4 flex-grow text-xs leading-relaxed text-slate-600">
                  <p>Buat dua calculated field berikut di Looker Studio untuk perbandingan harian konsisten antar karyawan:</p>
                  <div className="space-y-2 border-l-2 border-indigo-500 pl-3">
                    <h4 className="font-bold text-slate-800 text-[11px]">A. Rerata Qty / Hari</h4>
                    <div className="bg-slate-50 p-1.5 rounded border border-slate-200 font-mono text-[10px] text-indigo-800">
                      SUM(Jumlah Barang) / COUNT_DISTINCT(Tanggal)
                    </div>
                  </div>
                  <div className="space-y-2 border-l-2 border-indigo-500 pt-3">
                    <h4 className="font-bold text-slate-800 text-[11px]">B. Rerata Rupiah / Hari</h4>
                    <div className="bg-slate-50 p-1.5 rounded border border-slate-200 font-mono text-[10px] text-indigo-800">
                      SUM(Total Upah) / COUNT_DISTINCT(Tanggal)
                    </div>
                  </div>
                </div>
              </div>

              <div className="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex flex-col">
                <div className="flex items-center space-x-3 mb-4">
                  <div className="bg-indigo-100 text-indigo-700 p-2.5 rounded-xl">
                    <Users className="w-5 h-5" />
                  </div>
                  <div>
                    <h3 className="text-sm font-bold text-slate-900">3. Filter Status Karyawan</h3>
                    <p className="text-[11px] text-slate-500 font-sans">Penyaringan Data Blend</p>
                  </div>
                </div>
                <div className="space-y-4 flex-grow text-xs leading-relaxed text-slate-600 font-sans">
                  <p>Saat menggabungkan tabel pengerjaan harian dengan master karyawan (*Data Blend*):</p>
                  <ul className="list-disc pl-4 text-slate-500 text-[11px] space-y-2">
                    <li>Gunakan komponen **Scorecard** baru dengan filter: <code className="bg-slate-100 px-1 py-0.5 rounded text-blue-600">Status = "Active"</code> untuk melacak karyawan aktif saat ini.</li>
                    <li>Gunakan **COUNT_DISTINCT** pada nama karyawan magang untuk mendapatkan jumlah individu unik yang terpantau.</li>
                  </ul>
                </div>
              </div>

            </div>
          </div>
        )}

      </main>

      {/* FOOTER */}
      <footer className="bg-white border-t border-slate-200 mt-auto py-6">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div className="flex items-center space-x-2">
            <span className="font-bold text-slate-700">SMJ Productivity Dashboard v2.6</span>
            <span>•</span>
            <span>Hybrid CSV &amp; Excel Multi-Sheet Engine</span>
          </div>
          <p>© 2026 PT. SMJ Pemagangan Mandiri. Semua Hak Dilindungi.</p>
        </div>
      </footer>

      {/* MODAL DETAIL KINERJA INDIVIDUAL */}
      {isModalOpen && selectedEmployee && (
        <div className="fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-white rounded-2xl max-w-lg w-full overflow-hidden shadow-2xl border border-slate-200">
            <div className="bg-slate-900 text-white p-5 flex items-center justify-between">
              <div className="flex items-center space-x-3">
                <div className="bg-blue-600 text-white p-2 rounded-xl">
                  <Users className="w-5 h-5" />
                </div>
                <div>
                  <h3 className="font-bold text-sm">{selectedEmployee.nama}</h3>
                  <div className="flex items-center gap-1.5 mt-0.5">
                    <span className={`w-2 h-2 rounded-full ${selectedEmployee.status === 'Active' ? 'bg-emerald-400 animate-pulse' : 'bg-rose-400 animate-ping'}`}></span>
                    <span className={`text-[11px] font-bold uppercase tracking-wider ${selectedEmployee.status === 'Active' ? 'text-emerald-400' : 'text-rose-400'}`}>
                      {selectedEmployee.status === 'Active' ? 'Karyawan Aktif (Active)' : 'Selesai Magang (Inactive)'}
                    </span>
                  </div>
                </div>
              </div>
              <button onClick={() => setIsModalOpen(false)} className="text-slate-400 hover:text-white transition">
                <X className="w-5 h-5" />
              </button>
            </div>
            
            <div className="p-6 space-y-4 text-xs">
              <div className="bg-slate-50 border border-slate-200/60 p-3.5 rounded-xl grid grid-cols-2 gap-4 text-left">
                <div>
                  <p className="text-[10px] text-slate-400 font-bold uppercase tracking-wider mb-0.5">Masa Kerja Terpilih</p>
                  <div className="text-sm font-black text-slate-950">
                    {selectedEmployee.totalDays} Hari <span className="text-slate-400 font-medium text-xs">/ (~{(selectedEmployee.totalDays / 6).toFixed(1)} Minggu)</span>
                  </div>
                </div>
                <div>
                  <p className="text-[10px] text-slate-400 font-bold uppercase tracking-wider mb-0.5">Tanggal Bergabung</p>
                  <p className="text-sm font-bold text-slate-800">{selectedEmployee.joinDate || "-"}</p>
                </div>
                {selectedEmployee.status === "Inactive" && (
                  <div className="col-span-2">
                    <p className="text-[10px] text-red-500 font-bold uppercase tracking-wider mb-0.5">Tanggal Keluar (Inactive Date)</p>
                    <p className="text-sm font-bold text-red-600">{selectedEmployee.exitDate || "-"}</p>
                  </div>
                )}
              </div>

              <div className="grid grid-cols-2 gap-4 pb-4 border-b border-slate-100">
                <div className="bg-blue-50 p-3 rounded-xl border border-blue-100">
                  <p className="text-[10px] text-blue-600 font-bold uppercase tracking-wider mb-0.5">Total Quantity</p>
                  <p className="text-base font-extrabold text-blue-900">{selectedEmployee.totalQty.toLocaleString('id-ID')} Pcs</p>
                  <p className="text-[9px] text-blue-500 mt-1">Ø Rerata: <strong>{selectedEmployee.totalDays > 0 ? Math.round(selectedEmployee.totalQty / selectedEmployee.totalDays).toLocaleString('id-ID') : 0} Pcs</strong>/hari</p>
                </div>
                <div className="bg-indigo-50 p-3 rounded-xl border border-indigo-100">
                  <p className="text-[10px] text-indigo-600 font-bold uppercase tracking-wider mb-0.5">Total Produktivitas Upah</p>
                  <p className="text-base font-extrabold text-indigo-900">Rp {selectedEmployee.totalRp.toLocaleString('id-ID')}</p>
                  <p className="text-[9px] text-indigo-500 mt-1">Ø Rerata: <strong>Rp {selectedEmployee.totalDays > 0 ? Math.round(selectedEmployee.totalRp / selectedEmployee.totalDays).toLocaleString('id-ID') : 0}</strong>/hari</p>
                </div>
              </div>

              <div>
                <h4 className="font-bold text-slate-800 mb-2">Riwayat Log Pekerjaan (Filter Aktif)</h4>
                <div className="space-y-1 max-h-[180px] overflow-y-auto custom-scrollbar pr-1">
                  {selectedEmployee.records.map((d, index) => (
                    <div key={index} className="flex justify-between items-center py-2 border-b border-slate-100 last:border-b-0">
                      <div>
                        <p className="font-semibold text-slate-800 text-[11px]">{d.SKU}</p>
                        <p className="text-[10px] text-slate-400">{d.Tanggal}</p>
                      </div>
                      <div className="text-right">
                        <p className="font-bold text-slate-800">{(d.Qty || 0).toLocaleString('id-ID')} Pcs</p>
                        <p className="text-[10px] text-emerald-600 font-semibold">Rp {(d.Upah || 0).toLocaleString('id-ID')}</p>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </div>

            <div className="bg-slate-50 px-6 py-4 border-t border-slate-100 flex justify-end">
              <button onClick={() => setIsModalOpen(false)} className="bg-slate-900 text-white px-4 py-2 rounded-lg font-bold hover:bg-slate-800 transition">
                Tutup Detail
              </button>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}
