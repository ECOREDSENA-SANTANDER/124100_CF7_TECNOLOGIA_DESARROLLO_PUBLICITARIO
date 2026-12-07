<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    cuestionario: {
      tema: 'Nombre del CF',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión del proceso de comunicación, sus técnicas, medios y elementos para estructurar un plan de comunicación integral.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!',
      titulo_reprobado: 'VUELVA A INTENTARLO',
      preguntas: [
        {
          id: 1,
          texto: '¿Qué caracteriza la comunicación empresarial de doble vía?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Difundir mensajes sin habilitar canales de respuesta.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Incorporar las respuestas del consumidor en las decisiones.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Concentrar la comunicación en anuncios institucionales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Transmitir información únicamente desde la empresa.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 2,
          texto:
            'Una marca publica un video y recibe consultas de sus clientes. ¿Qué elemento representan las consultas?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El código audiovisual.', esCorrecta: false },
            { id: 'b', texto: 'El canal de difusión.', esCorrecta: false },
            { id: 'c', texto: 'El mensaje inicial.', esCorrecta: false },
            { id: 'd', texto: 'La realimentación.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 3,
          texto:
            'En una campaña de lanzamiento, ¿quién cumple el papel de anunciante?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'La empresa propietaria de la marca promocionada.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'El público que recibe la comunicación.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'El medio por el que circula el anuncio.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'El consumidor que recomienda el producto.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 4,
          texto:
            'Una empresa utiliza lenguaje gráfico y textual en una pieza. ¿Qué elemento del proceso está definiendo?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'El receptor.', esCorrecta: false },
            { id: 'b', texto: 'El canal.', esCorrecta: false },
            { id: 'c', texto: 'El código.', esCorrecta: true },
            { id: 'd', texto: 'La realimentación.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 5,
          texto:
            '¿Qué técnica corresponde a la contratación de un espacio para difundir un anuncio comercial?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Publicidad.', esCorrecta: true },
            { id: 'b', texto: 'Relaciones públicas.', esCorrecta: false },
            { id: 'c', texto: 'Propaganda.', esCorrecta: false },
            { id: 'd', texto: 'Prensa gratuita.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 6,
          texto:
            'Una empresa organiza encuentros con sus aliados para fortalecer la confianza institucional. ¿Qué técnica aplica?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Promoción de ventas.', esCorrecta: false },
            { id: 'b', texto: 'Publicidad pagada.', esCorrecta: false },
            { id: 'c', texto: 'Relaciones públicas.', esCorrecta: true },
            { id: 'd', texto: 'Propaganda.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 7,
          texto:
            'Un colectivo difunde una idea para conseguir adhesión a una causa, sin buscar una venta. ¿Qué técnica emplea?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Promoción de ventas.', esCorrecta: false },
            { id: 'b', texto: 'Publicidad comercial.', esCorrecta: false },
            { id: 'c', texto: 'Mercadeo directo.', esCorrecta: false },
            { id: 'd', texto: 'Propaganda.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 8,
          texto:
            'Un periódico publica espontáneamente una noticia sobre una marca sin cobrarle por el espacio. ¿Qué técnica representa?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Publicidad pagada.', esCorrecta: false },
            { id: 'b', texto: 'Prensa gratuita.', esCorrecta: true },
            { id: 'c', texto: 'Promoción de ventas.', esCorrecta: false },
            { id: 'd', texto: 'Mercadeo directo.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 9,
          texto:
            'Una tienda ofrece cupones válidos durante tres días para incentivar compras. ¿Qué técnica utiliza?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Relaciones públicas.', esCorrecta: false },
            { id: 'b', texto: 'Propaganda.', esCorrecta: false },
            { id: 'c', texto: 'Promoción de ventas.', esCorrecta: true },
            { id: 'd', texto: 'Prensa gratuita.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 10,
          texto:
            '¿Qué factores deben orientar la selección de medios de comunicación?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Perfil del público, presupuesto y características del producto.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto:
                'Identidad visual, organigrama y antigüedad de la empresa.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Número de proveedores, inventario y horarios laborales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Preferencias del diseñador, mobiliario y ubicación administrativa.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 11,
          texto:
            'Una empresa requiere difundir cuñas auditivas a una audiencia regional. ¿Qué medio convencional resulta adecuado?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Revista.', esCorrecta: false },
            { id: 'b', texto: 'Prensa escrita.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Publicidad exterior impresa.',
              esCorrecta: false,
            },
            { id: 'd', texto: 'Radio.', esCorrecta: true },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 12,
          texto: '¿Qué distingue las acciones *BTL* de la comunicación *ATL*?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Priorizan la difusión masiva en medios convencionales.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Se orientan a segmentos concretos mediante medios no masivos.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Se concentran en la compra de espacios televisivos.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto:
                'Buscan alcanzar audiencias generales mediante prensa nacional.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 13,
          texto:
            'Una marca realiza una intervención creativa en una plaza pública aprovechando su mobiliario. ¿Qué acción desarrolla?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Exhibición en el punto de venta.',
              esCorrecta: false,
            },
            { id: 'b', texto: 'Publicidad en revistas.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Promoción mediante cupones digitales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Mercadeo en espacios públicos.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 14,
          texto:
            'Un supermercado reorganiza la exhibición de productos para favorecer su promoción. ¿Qué técnica aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Relaciones públicas.', esCorrecta: false },
            { id: 'b', texto: '*Merchandising*.', esCorrecta: true },
            { id: 'c', texto: 'Prensa gratuita.', esCorrecta: false },
            { id: 'd', texto: 'Publicidad radial.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 15,
          texto:
            'Una marca invita a consumidores a participar en una experiencia interactiva para favorecer su recordación. ¿Qué acción realiza?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: 'Publicidad en prensa.', esCorrecta: false },
            {
              id: 'b',
              texto: 'Difusión de cuñas radiales.',
              esCorrecta: false,
            },
            { id: 'c', texto: 'Activación de marca.', esCorrecta: true },
            { id: 'd', texto: 'Pauta en revistas.', esCorrecta: false },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 16,
          texto:
            '¿Qué insumos se requieren antes de estructurar el plan de comunicación?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Descripción del producto, segmentación y objetivos de *marketing*.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Actividades, responsables e indicadores finales.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto:
                'Recursos técnicos, tecnológicos y financieros ejecutados.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Piezas terminadas, informes de resultados y facturas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 17,
          texto:
            '¿Cuál de los siguientes objetivos cumple con los criterios *SMART*?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Mejorar la comunicación con todos los consumidores.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto:
                'Aumentar un 10% las solicitudes de información en tres meses.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Incrementar considerablemente la presencia de la marca.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Generar más interacción cuando sea posible.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 18,
          texto:
            'Una empresa ofrece tarjetas de puntos para conservar a sus clientes actuales. ¿Qué estrategia desarrolla?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            { id: 'a', texto: '*Marketing* de captación.', esCorrecta: false },
            { id: 'b', texto: 'Estrategia de marca única.', esCorrecta: false },
            {
              id: 'c',
              texto: 'Estrategia de diferenciación corporativa.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '*Marketing* de fidelización.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 19,
          texto:
            '¿Qué función cumplen los responsables en el plan de comunicación?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto:
                'Coordinar actividades y gestionar los recursos requeridos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Establecer únicamente el lenguaje gráfico de las piezas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Definir exclusivamente la segmentación del mercado.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Sustituir los indicadores por opiniones personales.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
        {
          id: 20,
          texto:
            'Si el objetivo es aumentar las inscripciones en un 15% en dos meses, ¿qué indicador permite evaluar su cumplimiento?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Cantidad de canales disponibles para anunciarse.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Número de integrantes del equipo creativo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Porcentaje de incremento de inscripciones en dos meses.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Valor de los equipos utilizados en la campaña.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Ha identificado correctamente los conceptos del plan de comunicación.',
          mensaje_incorrecto:
            'Repase los contenidos del plan de comunicación para fortalecer su comprensión.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Continúe aplicando sus conocimientos en la elaboración de planes de comunicación.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Repase el proceso, las técnicas, los medios y la estructura del plan de comunicación e intente nuevamente.',
    },
  }),
}
</script>
