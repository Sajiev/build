# build
package com.sirippulock.app

import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.media.AudioAttributes
import android.media.SoundPool
import android.os.Handler
import android.os.Looper
import android.os.SystemClock
import android.service.wallpaper.WallpaperService
import android.view.MotionEvent
import android.view.SurfaceHolder

class SirippuWallpaperService : WallpaperService() {

    override fun onCreateEngine(): Engine = SirippuEngine()

    inner class SirippuEngine : Engine() {
        private val handler = Handler(Looper.getMainLooper())
        private var visible = false
        private var lastTapMs = 0L
        private var lastSoundMs = 0L
        private val soundCooldownMs = 30_000L // 30 seconds between sound plays

        private val bgPaint = Paint().apply { color = Color.parseColor("#11131A") }
        private val ringPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            color = Color.parseColor("#FFB703")
            style = Paint.Style.STROKE
            strokeWidth = 10f
        }
        private val textPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            color = Color.WHITE
            textSize = 54f
            textAlign = Paint.Align.CENTER
        }

        private val soundPool: SoundPool = SoundPool.Builder()
            .setMaxStreams(2)
            .setAudioAttributes(
                AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_SPEECH)
                    .build()
            )
            .build()

        private var tapSoundId: Int = 0
        private var soundLoaded = false

        private val drawRunnable = object : Runnable {
            override fun run() {
                drawFrame()
                if (visible) {
                    handler.postDelayed(this, 33L) // ~30 fps
                }
            }
        }

        override fun onCreate(surfaceHolder: SurfaceHolder?) {
            super.onCreate(surfaceHolder)
            setTouchEventsEnabled(true)
            soundPool.setOnLoadCompleteListener { _, sampleId, status ->
                if (status == 0 && sampleId == tapSoundId) {
                    soundLoaded = true
                }
            }
            // Replace R.raw.tap_line with your own audio file in res/raw/
            tapSoundId = soundPool.load(this@SirippuWallpaperService, R.raw.tap_line, 1)
        }

        override fun onVisibilityChanged(visible: Boolean) {
            this.visible = visible
            handler.removeCallbacks(drawRunnable)
            if (visible) {
                handler.post(drawRunnable)
            }
        }

        override fun onTouchEvent(event: MotionEvent?) {
            super.onTouchEvent(event)
            if (event?.action == MotionEvent.ACTION_DOWN) {
                val now = SystemClock.elapsedRealtime()
                lastTapMs = now
                if (soundLoaded && now - lastSoundMs >= soundCooldownMs) {
                    lastSoundMs = now
                    soundPool.play(tapSoundId, 1.0f, 1.0f, 1, 0, 1.0f)
                }
                drawFrame()
            }
        }

        override fun onDestroy() {
            super.onDestroy()
            handler.removeCallbacks(drawRunnable)
            soundPool.release()
        }

        private fun drawFrame() {
            val holder = surfaceHolder ?: return
            var canvas: Canvas? = null
            try {
                canvas = holder.lockCanvas() ?: return
                canvas.drawRect(0f, 0f, canvas.width.toFloat(), canvas.height.toFloat(), bgPaint)

                val cx = canvas.width / 2f
                val cy = canvas.height / 2f
                val elapsedSinceTap = SystemClock.elapsedRealtime() - lastTapMs
                val pulseRadius = if (lastTapMs > 0L && elapsedSinceTap < 800L) {
                    120f + (elapsedSinceTap / 800f) * 90f
                } else {
                    120f
                }

                canvas.drawCircle(cx, cy - 80f, pulseRadius, ringPaint)
                canvas.drawText("SirippuLock Ready", cx, cy + 140f, textPaint)
            } finally {
                canvas?.let { holder.unlockCanvasAndPost(it) }
            }
        }
    }
}
