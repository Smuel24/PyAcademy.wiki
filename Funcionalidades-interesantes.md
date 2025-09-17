# Funcionalidades interesantes:

**Seguimiento del progreso del estudiante:**

**Descripción:** Registra el avance de cada estudiante dentro de un curso y muestra su progreso en porcentaje.
 
Archivo: app/models.py, view.py y course_content.html
 
@csrf_exempt
@login_required
def update_progress_video(request, slug, resource_id):
   
    if request.method == "POST":
        user = request.user
        try:
            course = Course.objects.get(slug=slug)
            resource = Resource.objects.get(id=resource_id, module__course=course)
            progress_obj, created = Progress.objects.get_or_create(
                curso=course,
                usuario=user,
                defaults={'porcentaje': 0, 'recursos_vistos': ""}
            )
            vistos = set(progress_obj.recursos_vistos.split(",")) if progress_obj.recursos_vistos else set()
            if str(resource.id) not in vistos:
                vistos.add(str(resource.id))
                total_recursos = Resource.objects.filter(module__course=course).count()
                porcentaje = round((len(vistos) / total_recursos) * 100, 2) if total_recursos else 0
                progress_obj.porcentaje = porcentaje
                progress_obj.recursos_vistos = ",".join(vistos)
                progress_obj.save()
            return JsonResponse({'progress': progress_obj.porcentaje})
        except Exception as e:
            return JsonResponse({'error': str(e)}, status=400)
    return JsonResponse({'error': 'Método no permitido'}, status=405)
 
**Generación de certificados en PDF:**
   *Descripción:* Cuando el estudiante finaliza un curso, el sistema genera automáticamente un certificado en formato PDF con sus datos.
 
Archivos: View.py, models.py y course_content 
 
@login_required
def generate_certificate_pdf(request, course_id):
    user = request.user
    course = get_object_or_404(Course, id=course_id)
 
    # Validar que el usuario tenga el curso pagado
    pago = Payment.objects.filter(curso=course, usuario=user, state='PAID').first()
    if not pago:
        return HttpResponseForbidden("No has pagado este curso.")
 
    # Validar que el progreso sea 100%
    progreso = Progress.objects.filter(curso=course, usuario=user, porcentaje__gte=100).first()
    if not progreso:
        return HttpResponseForbidden("No has completado el curso.")
 
    buffer = BytesIO()
    p = canvas.Canvas(buffer, pagesize=letter)
    p.setFont("Helvetica-Bold", 22)
    p.drawString(100, 700, "¡Felicitaciones por completar el curso!")
    p.setFont("Helvetica", 16)
    p.drawString(100, 650, f"Nombre: {user.get_full_name()}")
    p.drawString(100, 620, f"Curso: {course.title}")
    p.drawString(100, 590, f"Fecha: {timezone.now().strftime('%Y-%m-%d %H:%M')}")
    p.showPage()
    p.save()
    buffer.seek(0)
    return FileResponse(buffer, as_attachment=True, filename='certificado.pdf')