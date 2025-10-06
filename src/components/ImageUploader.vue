<template>
  <div class="container mt-10 mb-5">
    <div class="row g-5">
      <!-- Columna Dropzone arriba -->
      <div class="col-12 d-flex flex-column mb-4">
        <div class="card">
          <div class="card-header bg-primary">
            <h2 class="card-title  text-white">Subir imágenes</h2>
          </div>
          <div class="card-body">
            <form ref="dropzoneEl" class="dropzone" id="kt_dropzone" action="#"></form>
          </div>
        </div>
      </div>

      <!-- Columna izquierda: lista de imágenes -->
      <div class="col-12 col-lg-6 d-flex flex-column mb-4">
        <div class="card flex-grow-1">
          <div class="card-header bg-success">
            <h2 class="card-title text-white">Detalles de imágenes</h2>
          </div>
          <div class="card-body d-flex flex-column overflow-auto" style="max-height: 400px;">
            <div v-if="images.length === 0" class="alert alert-warning text-center">
              No hay resultados
            </div>

            <div v-for="(item, index) in images" :key="item.uid" class="card mb-3 shadow-sm">
              <div class="card-body d-flex align-items-center gap-3">
                <img :src="item.preview" class="rounded" style="max-width: 100px;" />
                <div class="flex-grow-1">
                  <div class="mb-2">
                    <label class="form-label fw-bold">Descripción</label>
                    <input v-model="item.descripcion" class="form-control" placeholder="Escribe una descripción" />
                  </div>
                  <div>
                    <label class="form-label fw-bold">Precio</label>
                    <input v-model="item.precio" type="number" class="form-control" placeholder="Ej: 1500" />
                  </div>
                </div>
                <button class="btn btn-danger" @click.prevent.stop="removeImageByUid(item.uid)">
                  <i class="bi bi-trash"></i>
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Columna derecha: Resultados -->
      <div class="col-12 col-lg-6 mb-4">
        <div class="card h-100">
          <div class="card-header d-flex justify-content-between align-items-center bg-warning">
            <h2 class="card-title text-white">📋 Resultado</h2>

            <div class="d-flex align-items-center gap-2">
              <!-- Select para elegir tipo de exportación -->
              <select v-model="exportType" class="form-select form-select-sm w-auto">
                <option value="default">PDF Default</option>
                <option value="iluminacion">PDF Iluminación</option>
              </select>

              <!-- Botón único para exportar -->
              <button type="button" class="btn btn-primary btn-sm" @click="exportPDF(exportType)">
                Exportar a PDF
              </button>
            </div>
          </div>

          <div class="p-3 text-end">
            <button class="btn btn-success" @click="guardarDatos">
              <i class="bi bi-save"></i> Guardar
            </button>
          </div>

          <div class="card-body d-flex flex-column overflow-auto" style="max-height: 400px;">
            <div v-if="images.length === 0" class="alert alert-info text-center">
              No hay resultados
            </div>

            <!-- Vista default -->
            <table v-else-if="exportType === 'default'" class="table table-striped mb-0">
              <thead>
                <tr>
                  <th>Imagen</th>
                  <th>Descripción</th>
                  <th>Precio</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="item in images" :key="item.uid">
                  <td><img :src="item.preview" style="max-width: 80px;" /></td>
                  <td>{{ item.descripcion }}</td>
                  <td>{{ item.precio }}</td>
                </tr>
              </tbody>
            </table>

            <!-- Vista iluminación con intercalado -->
            <div v-else-if="exportType === 'iluminacion'" class="d-flex flex-column gap-4">
              <div v-for="(item, index) in images" :key="item.uid" class="row align-items-center g-3">
                <!-- Imagen izquierda, texto derecha -->
                <template v-if="index % 2 === 0">
                  <div class="col-5 text-center">
                    <img :src="item.preview"
                      style="width: 100%; max-width: 200px; height: auto; border-radius: 8px; object-fit: cover;" />
                  </div>
                  <div class="col-7">
                    <h6 class="fw-bold">{{ item.descripcion || 'Sin descripción' }}</h6>
                    <p class="mb-0 text-muted">{{ item.precio || '—' }}</p>
                  </div>
                </template>

                <!-- Imagen derecha, texto izquierda -->
                <template v-else>
                  <div class="col-7 text-end">
                    <h6 class="fw-bold">{{ item.descripcion || 'Sin descripción' }}</h6>
                    <p class="mb-0 text-muted">{{ item.precio || '—' }}</p>
                  </div>
                  <div class="col-5 text-center">
                    <img :src="item.preview"
                      style="width: 100%; max-width: 200px; height: auto; border-radius: 8px; object-fit: cover;" />
                  </div>
                </template>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import jsPDF from "jspdf";
import autoTable from "jspdf-autotable";
import axios from "axios";

export default {
  name: "ImageUploader",
  data() {
    return {
      images: [],
      dropzone: null,
      exportType: 'default'
    };
  },
  mounted() {
    if (window.Dropzone) {
      window.Dropzone.autoDiscover = false;

      this.dropzone = new window.Dropzone(this.$refs.dropzoneEl, {
        url: "#",
        autoProcessQueue: false,
        maxFilesize: 1,
        acceptedFiles: "image/*",
        addRemoveLinks: true,
        dictDefaultMessage: `
          <div style="font-size: 1.25rem; font-weight: 600; text-align: center; margin-bottom: 0.25rem;">
            Selecciona imágenes o arrástralas aquí
          </div>
          <div style="font-size: 0.85rem; color: #6c757d; text-align: center;">
            Se pueden seleccionar varias imágenes (hasta 1 MB cada una)
          </div>
        `,
        dictFallbackMessage: `
          <div style="font-size: 1.25rem; font-weight: 600; text-align: center; margin-bottom: 0.25rem;">
            Tu navegador no soporta la carga de archivos mediante arrastrar y soltar
          </div>
        `,
        dictFileTooBig: "El archivo es demasiado grande ({{filesize}} MB). Tamaño máximo: {{maxFilesize}} MB.",
        dictInvalidFileType: "No puedes subir archivos de este tipo.",
        dictRemoveFile: "Eliminar",
        dictMaxFilesExceeded: "No puedes subir más archivos.",
        init: function () {
          this.on("addedfile", (file) => {
            file._uid = Date.now().toString() + Math.random().toString(36).substr(2, 9);

            if (file.size > this.options.maxFilesize * 1024 * 1024) {
              toastr.warning(`El archivo "${file.name}" es demasiado grande. Máximo 1 MB.`);
              this.removeFile(file);
              return;
            }

            if (!file.type.startsWith("image/")) {
              toastr.warning(`El archivo "${file.name}" no es una imagen válida.`);
              this.removeFile(file);
              return;
            }

            const reader = new FileReader();
            reader.onload = (e) => {
              const img = new Image();
              img.src = e.target.result;

              img.onload = () => {
                // === Crear canvas para comprimir ===
                const canvas = document.createElement("canvas");
                const ctx = canvas.getContext("2d");

                const MAX_WIDTH = 800;
                const MAX_HEIGHT = 800;

                let width = img.width;
                let height = img.height;

                // mantener proporción
                if (width > height) {
                  if (width > MAX_WIDTH) {
                    height *= MAX_WIDTH / width;
                    width = MAX_WIDTH;
                  }
                } else {
                  if (height > MAX_HEIGHT) {
                    width *= MAX_HEIGHT / height;
                    height = MAX_HEIGHT;
                  }
                }

                canvas.width = width;
                canvas.height = height;

                ctx.drawImage(img, 0, 0, width, height);

                // Exportar como JPEG comprimido
                const compressedDataUrl = canvas.toDataURL("image/jpeg", 0.7);

                window.vmUploader.images.push({
                  uid: file._uid,
                  file,
                  preview: compressedDataUrl, // guardamos comprimido
                  descripcion: "",
                  precio: null,
                });
              };
            };
            reader.readAsDataURL(file);
          });

          this.on("removedfile", (file) => {
            window.vmUploader.images = window.vmUploader.images.filter(i => i.uid !== file._uid);
          });
        }
      });

      window.vmUploader = this;
    }
  },
  methods: {

    async guardarDatos() {
      if (this.images.length === 0) {
        toastr.warning("No hay imágenes para guardar");
        return;
      }

      try {
        const payload = this.images.map(img => ({
          descripcion: img.descripcion,
          precio: img.precio,
          preview: img.preview
        }));

        const response = await axios.post("http://localhost:8000/api/guardar-imagenes", {
          images: payload
        });

        toastr.success("Datos guardados correctamente ✅");
        console.log("Respuesta del servidor:", response.data);
      } catch (error) {
        toastr.error("Error al guardar los datos ❌");
        console.error(error);
      }
    },
    removeImageByUid(uid) {

      if (this.dropzone) {
        const dzFile = this.dropzone.files.find(f => f._uid === uid);
        if (dzFile) this.dropzone.removeFile(dzFile);
      }

      this.images = this.images.filter(i => i.uid !== uid);
    },
    exportPDF(tipo) {
      if (this.images.length === 0) return;

      const doc = new jsPDF();
      const today = new Date();
      const fecha = today.toLocaleDateString();

      if (tipo === 'default') {
        // === PDF Default (igual que tu código actual) ===
        const tableData = this.images.map(img => ["", img.descripcion, img.precio]);

        const promises = this.images.map(img => {
          return new Promise(resolve => {
            const image = new Image();
            image.src = img.preview;
            image.onload = () => {
              img._dataUrl = img.preview;
              img._width = 30;
              img._height = 30;
              resolve();
            };
          });
        });

        Promise.all(promises).then(() => {
          autoTable(doc, {
            head: [["Imagen", "Descripción", "Precio"]],
            body: tableData,
            startY: 20,
            styles: { cellPadding: 5, minCellHeight: 35, fontSize: 10 },
            headStyles: {
              fillColor: [198, 239, 206],
              textColor: 0,
              fontStyle: 'bold',
              halign: 'center',
              valign: 'middle',
            },
            didDrawCell: data => {
              if (data.column.index === 0 && data.cell.section === "body") {
                const img = this.images[data.row.index];
                const cellWidth = data.cell.width;
                const cellHeight = data.cell.height;
                const x = data.cell.x + (cellWidth - img._width) / 2;
                const y = data.cell.y + (cellHeight - img._height) / 2;
                doc.addImage(img._dataUrl, "JPEG", x, y, img._width, img._height);
              }
            },
          });
          doc.save("Catalogo " + fecha + ".pdf");
        });

      } else if (tipo === 'iluminacion') {
        let yOffset = 30;

        // Agregar título centrado
        const titulo = "Catálogo Iluminación";
        doc.setFontSize(18);
        doc.setFont("helvetica", "bold");
        doc.text(titulo, doc.internal.pageSize.width / 2, 20, { align: "center" });

        // Línea horizontal debajo del título
        doc.setLineWidth(0.5);
        doc.line(20, 25, doc.internal.pageSize.width - 20, 25);

        const promises = this.images.map(img => {
          return new Promise(resolve => {
            const image = new Image();
            image.src = img.preview;
            image.onload = () => {
              img._dataUrl = img.preview;
              img._width = 70;  // imagen más grande
              img._height = 70;
              resolve();
            };
          });
        });

        Promise.all(promises).then(() => {
          this.images.forEach((img, index) => {
            const imgX = index % 2 === 0 ? 20 : 100;
            const textX = index % 2 === 0 ? 100 : 20;
            const shadowOffset = 2;

            // sombra de la imagen
            doc.setDrawColor(200);
            doc.setFillColor(240);
            doc.rect(imgX + shadowOffset, yOffset + shadowOffset, img._width, img._height, "F");

            // imagen
            doc.addImage(img._dataUrl, "JPEG", imgX, yOffset, img._width, img._height);

            // descripción
            doc.setFontSize(12);
            doc.setFont("helvetica", "normal");
            const maxWidth = 80;
            const textLines = doc.splitTextToSize(img.descripcion, maxWidth);
            doc.text(textLines, textX, yOffset + 10);

            yOffset += 90;
            if (yOffset + 80 > doc.internal.pageSize.height) {
              doc.addPage();
              yOffset = 30;
            }
          });

          doc.save("Catalogo_Iluminacion_" + fecha + ".pdf");
        });
      }
    }
  }
};
</script>

<style>
body,
.container {
  background-color: #f0f0f0;
  /* gris claro */
  background-image: url('https://www.transparenttextures.com/patterns/asfalt-light.png');
  /* textura */
  background-repeat: repeat;
  background-size: auto;
  min-height: 100vh;
}

.dropzone {
  border: 2px dashed #3699ff;
  border-radius: 0.475rem;
  background: #f1faff;
  padding: 30px;
  text-align: center;
}

.mb-4 {
  margin-bottom: 1.5rem !important;
}
</style>