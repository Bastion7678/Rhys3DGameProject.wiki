this is the page where i will keep all the code i used for my game:

```cs
public class BowVersion1 : MonoBehaviour
{

    public UnityEvent OnGunShoot;
    public float FireCooldown;
    private float CurrentCooldown;

    [SerializeField]
    RangedDamage RangedDamageScript;
    void Start()
    {
        CurrentCooldown = FireCooldown;
    }

    void Update()
    {
        if (Input.GetMouseButtonDown(0))
        {
            if (CurrentCooldown >= FireCooldown)
            {
                OnGunShoot.Invoke();
                RangedDamageScript = GetComponent<RangedDamage>();
                RangedDamageScript.Shoot();
                CurrentCooldown = 0;
            }
        }
        else
        {
            if (CurrentCooldown < FireCooldown)
            {
                CurrentCooldown += Time.deltaTime;
            }

        }
    }
}
```
this was my code for the bow i created which is what gave me a fire cooldown and damage and range changer.

```cs
using NUnit.Framework;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;


public class RangedDamage : MonoBehaviour
{
    public float Damage;
    public float BulletRange;
    private Transform PlayerCamera;

    private void Start()
    {
        PlayerCamera = Camera.main.transform;
    }

    public void Shoot()
    {

        Debug.Log("shot");
        Ray gunRay = new Ray(PlayerCamera.position, PlayerCamera.forward);
        if (Physics.Raycast(gunRay, out RaycastHit hitInfo, BulletRange))
        {
            Debug.Log("hit");
            if (hitInfo.collider.gameObject.TryGetComponent(out Targets enemy))
            {
                enemy.Health -= Damage;
                Debug.Log("Hits");
            }
            

            
        }
    }
```

```cs
using UnityEngine;

public class Targets : MonoBehaviour
{
    [SerializeField] private float startingHealth;
    private float health;
    public float Health
    {

        get
        {
            return health;
        }
        set
        {
                       health = value;
            Debug.Log(health);
            if (health <= 0)
            {
                Destroy(gameObject);
            }
        }
    }
    private void Start()
    {
        Health = startingHealth;
    }

    void Update()
    {
        if (health <= 0)
        {
           
            Destroy(gameObject);
        }
    }
```

```cs
public class PlayerMovement : MonoBehaviour
{
    [Header("Movement")]
    public float moveSpeed;

    public float groundDrag;

    [Header("GroundCheck")]
    public float playerHeight;
    public LayerMask whatIsGround;
    bool grounded;

    public Transform orientation;

    float horizontalInput;
    float verticalInput;

    Vector3 moveDirection;

    Rigidbody rb;

    private void Start()
    {
        rb = GetComponent<Rigidbody>();
        rb.freezeRotation = true;
    }

    private void Update()
    {
        grounded = Physics.Raycast(transform.position, Vector3.down, playerHeight * 0.5f + 0.2f, whatIsGround);

        MyInput();

        if (grounded)
        {
            rb.linearDamping = groundDrag;
        }
        else
        {
            rb.linearDamping = 0;
        }

        if (Input.GetKeyDown("escape"))
        {
            Application.Quit();
        }
    }

    private void FixedUpdate()
    {
        MovePlayer();

        speedcontrol();
    }

    private void MyInput()
    {
        horizontalInput = Input.GetAxisRaw("Horizontal");
        verticalInput = Input.GetAxisRaw("Vertical");
    }

    private void MovePlayer()
    {
        moveDirection = orientation.forward * verticalInput + orientation.right * horizontalInput;

        rb.AddForce(moveDirection.normalized * moveSpeed * 10f, ForceMode.Force);
    }

    private void speedcontrol()
    {
        Vector3 flatvel = new Vector3(rb.linearVelocity.x, 0f, rb.linearVelocity.z);

        if (flatvel.magnitude > moveSpeed)
        {
            Vector3 limitedVel = flatvel.normalized * moveSpeed;
            rb.linearVelocity = new Vector3(limitedVel.x, rb.linearVelocity.y, limitedVel.z);
        }
    }
```

```cs
public class PlayerCam : MonoBehaviour
{
    public float sensX;
    public float sensY;

    public Transform orientation;

    float XRotation;
    float yRotation;

    private void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    private void Update()
    {
        float mouseX = Input.GetAxis("Mouse X") * Time.deltaTime * sensX;
        float mouseY = Input.GetAxis("Mouse Y") * Time.deltaTime * sensY;
        yRotation += mouseX;
        XRotation -= mouseY;
        XRotation = Mathf.Clamp(XRotation, -90f, 90f);
        transform.rotation = Quaternion.Euler(XRotation, yRotation, 0);
        orientation.rotation = Quaternion.Euler(0, yRotation, 0);
    }
```

```cs
public class MoveCamera : MonoBehaviour
{
    public Transform cameraPosition;

    private void Update()
    {
       transform.position = cameraPosition.position;
    }
}
```

```cs
public class MainMenu : MonoBehaviour
{
    void Start()
    {
        Cursor.visible = true;
    }
    public void StartGame()
    {
        SceneManager.LoadScene(1);
    }

    public void QuitGame()
    {
        Application.Quit();
    }

    private void Update()
    {
        if (Input.GetKeyDown("escape"))
        {
            Application.Quit();
        }
    }
```

```cs
public class finishscript : MonoBehaviour
{
    public void OnTriggerEnter(Collider collision)
    {       
        if (collision.CompareTag("Player"))
        {
            SceneManager.LoadScene(0);
        }
    }
}
```

```cs

```
