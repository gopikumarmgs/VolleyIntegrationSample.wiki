# Welcome to the VolleyIntegrationSample wiki!

Volley is a networking library developed by Google and introduced during Google I/O 2013. The Networking class capable of working without interfering with the user experience.

## How To Configure Volley

Open build.gradle(Module:app) (module level) and add the following dependencies;


  dependencies {
      compile 'com.android.volley:volley:1.0.0'
  }

## How to Use Volley

Create a class extends Application Class and initiate Volley.newRequestQueue(this);

Initiate the Image Loader for image service calls. 


    public class VolleyApplication extends Application {

    private static VolleyApplication sInstance;

    private RequestQueue mRequestQueue;

    private ImageLoader mImageLoader;

    @Override
    public void onCreate() {
        super.onCreate();
        mRequestQueue = Volley.newRequestQueue(this);
        mImageLoader = new ImageLoader(mRequestQueue,
                new ImageLoader.ImageCache() {
                    private final LruCache<String, Bitmap>
                            cache = new LruCache<String, Bitmap>(20);

                    @Override
                    public Bitmap getBitmap(String url) {
                        return cache.get(url);
                    }

                    @Override
                    public void putBitmap(String url, Bitmap bitmap) {
                        cache.put(url, bitmap);
                    }
                });
        sInstance = this;
    }

    public synchronized static VolleyApplication getInstance() {
        return sInstance;
    }

    public RequestQueue getRequestQueue() {
        return mRequestQueue;
    }

    public ImageLoader getmImageLoader() {
        return mImageLoader;
    }
  }

From your activity initiate StringRequestObject or JsonRequestObject or ImageLoader and Add with the Request Queue. 

Volley will Take care Everything.