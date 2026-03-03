
<script>
import axios from "axios"

export default {
  data() {
    return {
      email: "",
      password: "",
      message: ""
    }
  },

  methods: {
    async login() {
      try {
        const res = await axios.post(
          "http://127.0.0.1:8000/api/login_check",
          {
            username: this.email,
            password: this.password
          }
        )

        // ⭐ Sauvegarde token
        localStorage.setItem("token", res.data.token)

        this.message = "✅ Connecté !"

      } catch (err) {
        this.message = "❌ Erreur login"
      }
    }
  }
}
</script>
