`import sys`
`import ctypes`
`from ctypes import (`
    `WinDLL, c_uint32, c_uint8, c_double, c_char_p, c_void_p,`
    `POINTER, byref, create_string_buffer`
`)`

`import numpy as np`
`from PyQt5.QtCore import Qt`
`from PyQt5.QtGui import QImage, QPixmap`
`from PyQt5.QtWidgets import QApplication, QWidget, QLabel, QPushButton, QVBoxLayout, QMessageBox`

`# =========================`
`# 必要に応じて修正`
`# =========================`
`QHY_DLL = r"C:\Program Files\QHYCCD\AllInOne\sdk\x64\qhyccd.dll"   # PATH が通っていなければフルパスにする`
`EXPOSURE_US = 50000       # 50 ms`

`# QHY の古い公開 SDK enum では CONTROL_EXPOSURE = 8`
`# もし手元の qhyccdcamdef.h と違う場合は、この値をそちらに合わせて修正`
`CONTROL_EXPOSURE = 8`

`QHYCCD_SUCCESS = 0`
`QHYCCD_ERROR = 0xFFFFFFFF  # 実質 -1 扱い`


`class QHYCamera:`
    `def __init__(self, dll_path: str):`
        `self.dll = WinDLL(dll_path)`
        `self.cam = None`
        `self._setup_functions()`
        `self._init_sdk_and_open_first_camera()`

    `def _setup_functions(self):`
        `self.dll.InitQHYCCDResource.restype = c_uint32`

        `self.dll.ReleaseQHYCCDResource.restype = c_uint32`

        `self.dll.ScanQHYCCD.restype = c_uint32`

        `self.dll.GetQHYCCDId.argtypes = [c_uint32, c_char_p]`
        `self.dll.GetQHYCCDId.restype = c_uint32`

        `self.dll.OpenQHYCCD.argtypes = [c_char_p]`
        `self.dll.OpenQHYCCD.restype = c_void_p`

        `self.dll.CloseQHYCCD.argtypes = [c_void_p]`
        `self.dll.CloseQHYCCD.restype = c_uint32`

        `self.dll.SetQHYCCDStreamMode.argtypes = [c_void_p, c_uint8]`
        `self.dll.SetQHYCCDStreamMode.restype = c_uint32`

        `self.dll.InitQHYCCD.argtypes = [c_void_p]`
        `self.dll.InitQHYCCD.restype = c_uint32`

        `self.dll.SetQHYCCDParam.argtypes = [c_void_p, ctypes.c_int, c_double]`
        `self.dll.SetQHYCCDParam.restype = c_uint32`

        `self.dll.GetQHYCCDMemLength.argtypes = [c_void_p]`
        `self.dll.GetQHYCCDMemLength.restype = c_uint32`

        `self.dll.ExpQHYCCDSingleFrame.argtypes = [c_void_p]`
        `self.dll.ExpQHYCCDSingleFrame.restype = c_uint32`

        `self.dll.GetQHYCCDSingleFrame.argtypes = [`
            `c_void_p,`
            `POINTER(c_uint32), POINTER(c_uint32),`
            `POINTER(c_uint32), POINTER(c_uint32),`
            `POINTER(c_uint8)`
        `]`
        `self.dll.GetQHYCCDSingleFrame.restype = c_uint32`

    `def _check_ok(self, ret, message: str):`
        `if ret != QHYCCD_SUCCESS:`
            `raise RuntimeError(f"{message} failed (ret={ret})")`

    `def _init_sdk_and_open_first_camera(self):`
        `ret = self.dll.InitQHYCCDResource()`
        `self._check_ok(ret, "InitQHYCCDResource")`

        `num = self.dll.ScanQHYCCD()`
        `if num <= 0:`
            `raise RuntimeError("QHY camera not found")`

        `cam_id = create_string_buffer(32)`
        `ret = self.dll.GetQHYCCDId(0, cam_id)`
        `self._check_ok(ret, "GetQHYCCDId")`

        `self.cam = self.dll.OpenQHYCCD(cam_id)`
        `if not self.cam:`
            `raise RuntimeError("OpenQHYCCD failed")`

        `# single-frame mode = 0`
        `ret = self.dll.SetQHYCCDStreamMode(self.cam, 0)`
        `self._check_ok(ret, "SetQHYCCDStreamMode(single)")`

        `ret = self.dll.InitQHYCCD(self.cam)`
        `self._check_ok(ret, "InitQHYCCD")`

    `def capture_one_frame(self, exposure_us: int = 50000) -> np.ndarray:`
        `# 露光時間設定（単位: us）`
        `ret = self.dll.SetQHYCCDParam(self.cam, CONTROL_EXPOSURE, float(exposure_us))`
        `self._check_ok(ret, "SetQHYCCDParam(CONTROL_EXPOSURE)")`

        `length = self.dll.GetQHYCCDMemLength(self.cam)`
        `if length <= 0:`
            `raise RuntimeError("GetQHYCCDMemLength failed")`

        `buf = (c_uint8 * length)()`

        `ret = self.dll.ExpQHYCCDSingleFrame(self.cam)`
        `if ret == QHYCCD_ERROR:`
            `raise RuntimeError(f"ExpQHYCCDSingleFrame failed (ret={ret})")`

        `w = c_uint32()`
        `h = c_uint32()`
        `bpp = c_uint32()`
        `channels = c_uint32()`

        `ret = self.dll.GetQHYCCDSingleFrame(`
            `self.cam,`
            `byref(w), byref(h), byref(bpp), byref(channels),`
            `buf`
        `)`
        `self._check_ok(ret, "GetQHYCCDSingleFrame")`

        `width = int(w.value)`
        `height = int(h.value)`
        `bits = int(bpp.value)`
        `ch = int(channels.value)`

        `arr8 = np.ctypeslib.as_array(buf)`

        `if ch != 1:`
            `raise RuntimeError(f"This minimal example expects mono camera data, but channels={ch}")`

        `if bits <= 8:`
            `img = arr8[:width * height].reshape(height, width).copy()`
            `return img`

        `if bits <= 16:`
            `img16 = arr8.view(np.uint16)[:width * height].reshape(height, width).copy()`

            `# 16bit -> 表示用8bitへ簡易正規化`
            `vmin = int(img16.min())`
            `vmax = int(img16.max())`
            `if vmax == vmin:`
                `return np.zeros_like(img16, dtype=np.uint8)`

            `img8 = ((img16.astype(np.float32) - vmin) * 255.0 / (vmax - vmin)).astype(np.uint8)`
            `return img8`

        `raise RuntimeError(f"Unsupported bit depth: {bits}")`

    `def close(self):`
        `if self.cam:`
            `self.dll.CloseQHYCCD(self.cam)`
            `self.cam = None`
        `self.dll.ReleaseQHYCCDResource()`


`class MainWindow(QWidget):`
    `def __init__(self):`
        `super().__init__()`
        `self.setWindowTitle("QHY294M Pro - Single Frame (PyQt)")`
        `self.resize(900, 700)`

        `self.label = QLabel("Press 'Capture 1 Frame'")`
        `self.label.setAlignment(Qt.AlignCenter)`
        `self.label.setMinimumSize(640, 480)`

        `self.button = QPushButton("Capture 1 Frame")`
        `self.button.clicked.connect(self.on_capture)`

        `layout = QVBoxLayout()`
        `layout.addWidget(self.label)`
        `layout.addWidget(self.button)`
        `self.setLayout(layout)`

        `self.last_img8 = None`

        `try:`
            `self.camera = QHYCamera(QHY_DLL)`
        `except Exception as e:`
            `self.camera = None`
            `QMessageBox.critical(self, "Camera init error", str(e))`
            `self.button.setEnabled(False)`

    `def on_capture(self):`
        `try:`
            `img8 = self.camera.capture_one_frame(EXPOSURE_US)`
            `self.last_img8 = np.ascontiguousarray(img8)`

            `h, w = self.last_img8.shape`
            `qimg = QImage(`
                `self.last_img8.data,`
                `w,`
                `h,`
                `w,`
                `QImage.Format_Grayscale8`
            `).copy()`

            `pix = QPixmap.fromImage(qimg)`
            `self.label.setPixmap(`
                `pix.scaled(`
                    `self.label.size(),`
                    `Qt.KeepAspectRatio,`
                    `Qt.FastTransformation`
                `)`
            `)`
        `except Exception as e:`
            `QMessageBox.critical(self, "Capture error", str(e))`

    `def closeEvent(self, event):`
        `if self.camera is not None:`
            `try:`
                `self.camera.close()`
            `except Exception:`
                `pass`
        `event.accept()`


`if __name__ == "__main__":`
    `app = QApplication(sys.argv)`
    `win = MainWindow()`
    `win.show()`
    `sys.exit(app.exec_())`